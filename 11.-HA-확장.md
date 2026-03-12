# 10. HA 확장

> 목표: 단일 Control Plane을 3중화하고, etcd 백업/복구·클러스터 업그레이드·인증서 갱신 절차를 정리한다.

---

## 1. 현재 구성과 HA 필요성

### 1.1 현재 구성의 한계

```text
[현재] 1 CP + 2 Worker
  → CP 장애 = 클러스터 제어면 전면 중단
  → kubectl, HPA, 스케줄링, 롤링 업데이트 모두 불가
  → 기존 Running Pod는 동작하지만 새 Pod 생성·복구 불가
```

### 1.2 목표 구성

```text
[목표] 3 CP + 2 Worker (AZ 분산)

AZ-a: CP-1 + Worker-1
AZ-b: CP-2 + Worker-2
AZ-c: CP-3 (제어면 전용)

  → AZ 1개 장애 시에도 CP 2/3 생존 → etcd quorum 유지
  → kubectl, HPA, 스케줄링 정상 동작
```

> **왜 3대인가?** etcd는 Raft consensus로 동작하므로 과반(quorum)이 살아있어야 쓰기가 가능하다. 2 CP는 1대 죽으면 quorum(2/2)을 잃어 1 CP와 동일한 결과다. 3 CP여야 1대 장애 시에도 2/3 quorum이 유지된다.

### 1.3 Stacked etcd vs External etcd

| 항목 | Stacked etcd | External etcd |
| --- | --- | --- |
| 구성 | CP 노드에 etcd 동거 | etcd 전용 노드 별도 운영 |
| 장점 | 노드 수 적음, 운영 단순 | etcd 장애가 CP에 영향 없음 |
| 단점 | CP 장애 = etcd 멤버도 손실 | 노드 6대 이상 필요, 운영 복잡 |
| **선택** | **Stacked etcd** | - |

> 현재 규모(3 CP)에서는 Stacked etcd가 적합하다. CP가 5대 이상이거나 etcd I/O가 병목일 때 External etcd를 재검토한다.

### 1.4 추가 비용

| 항목 | 사양 | 월 비용 (추정) |
| --- | --- | --- |
| CP-2 (AZ-b) | t4g.medium | ~$24 |
| CP-3 (AZ-c) | t4g.medium | ~$24 |
| EBS 30GB × 2 | gp3 | ~$5 |
| **합계** | | **~$53/월** |

---

## 2. 사전 준비

> **노드 네이밍 변경:** 01~02 가이드에서는 `k8s-master`(단일 CP)로 시작했다. HA 전환 시 CP가 3대로 늘어나므로 `k8s-cp-1`, `k8s-cp-2`, `k8s-cp-3`으로 네이밍을 변경한다. 기존 `k8s-master`는 `k8s-cp-1`에 해당한다. Worker 노드(`k8s-worker-1`, `k8s-worker-2`)는 그대로 유지한다.

### 2.1 네트워크 요구사항

CP 3대가 서로 통신하려면 Master SG에 다음 규칙이 필요하다. 기존 01 가이드에서 Master SG 자체 참조(self) 인바운드를 이미 설정했으므로, 새 CP 노드를 같은 SG에 넣으면 추가 규칙은 불필요하다.

| 포트 | 용도 | 비고 |
| --- | --- | --- |
| 6443 | kube-apiserver | CP 간 + Worker → CP |
| 2379-2380 | etcd peer/client | CP 간 (Master SG self) |
| 10250 | kubelet API | CP 간 + Worker |
| 10259 | kube-scheduler | CP self |
| 10257 | kube-controller-manager | CP self |
| 4789/UDP | Calico VXLAN | 모든 노드 간 |

### 2.2 로드밸런서 준비

CP 3대에 대한 API Server 로드밸런서가 필요하다. Worker와 외부 kubectl이 단일 엔드포인트로 접근해야 한다.

#### 옵션 A: NLB (권장)

```bash
# CP용 내부 NLB 생성 (Terraform 예시)
resource "aws_lb" "k8s_api" {
  name               = "k8s-api-lb"
  internal           = true          # 내부 전용
  load_balancer_type = "network"
  subnets            = [
    aws_subnet.private_az_a.id,
    aws_subnet.private_az_b.id,
    aws_subnet.private_az_c.id
  ]
}

resource "aws_lb_target_group" "k8s_api" {
  name     = "k8s-api-tg"
  port     = 6443
  protocol = "TCP"
  vpc_id   = aws_vpc.prod.id

  health_check {
    protocol = "TCP"
    port     = 6443
  }
}

resource "aws_lb_listener" "k8s_api" {
  load_balancer_arn = aws_lb.k8s_api.arn
  port              = 6443
  protocol          = "TCP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.k8s_api.arn
  }
}

# CP-1, CP-2, CP-3을 Target Group에 등록
resource "aws_lb_target_group_attachment" "cp" {
  for_each         = toset(["cp1", "cp2", "cp3"])
  target_group_arn = aws_lb_target_group.k8s_api.arn
  target_id        = aws_instance.cp[each.key].id
  port             = 6443
}
```

> **비용:** 내부 NLB ~$16/월 + 트래픽. CP 간 API 호출 트래픽은 적으므로 총 비용 영향은 미미.

#### 옵션 B: kube-vip (비용 절감)

NLB 비용을 줄이려면 kube-vip으로 VIP(Virtual IP)를 구성할 수 있다. 단, AWS VPC에서는 Elastic IP + 라우팅 테이블 조작이 필요하여 구성이 복잡하다. 초기에는 NLB를 권장하고, 비용 최적화 단계에서 재검토한다.

### 2.3 CP-2, CP-3 EC2 프로비저닝

01 가이드의 Master 노드와 동일한 사양으로 프로비저닝한다.

```bash
# CP-2 (AZ-b)
aws ec2 run-instances \
  --image-id <ubuntu-22.04-arm64-ami> \
  --instance-type t4g.medium \
  --subnet-id <private-subnet-az-b> \
  --security-group-ids <k8s-master-sg-id> \
  --iam-instance-profile Name=ssm-managed-instance \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":30,"VolumeType":"gp3"}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-cp-2},{Key=env,Value=prod},{Key=role,Value=k8s-cp}]' \
  --no-associate-public-ip-address

# CP-3 (AZ-c)
aws ec2 run-instances \
  --image-id <ubuntu-22.04-arm64-ami> \
  --instance-type t4g.medium \
  --subnet-id <private-subnet-az-c> \
  --security-group-ids <k8s-master-sg-id> \
  --iam-instance-profile Name=ssm-managed-instance \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":30,"VolumeType":"gp3"}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-cp-3},{Key=env,Value=prod},{Key=role,Value=k8s-cp}]' \
  --no-associate-public-ip-address
```

새 CP 노드에도 01 가이드 § 4(공통 설정)를 동일하게 적용한다: 커널 모듈, sysctl, containerd, kubeadm/kubelet/kubectl 설치.

---

## 3. Control Plane 확장 (1 CP → 3 CP)

### 3.1 기존 CP의 kubeadm 설정 업데이트

기존 1 CP 클러스터를 HA로 전환하려면, `controlPlaneEndpoint`를 NLB DNS로 변경해야 한다.

```bash
# CP-1에서 실행
# 1. 현재 kubeadm 설정 확인
kubectl -n kube-system get configmap kubeadm-config -o yaml

# 2. controlPlaneEndpoint 추가/변경
kubectl -n kube-system edit configmap kubeadm-config
# ClusterConfiguration 섹션에 추가:
#   controlPlaneEndpoint: "k8s-api-lb-xxxx.elb.ap-northeast-2.amazonaws.com:6443"
```

> **주의:** 기존 1 CP 클러스터를 HA로 전환하는 것은 kubeadm에서 공식 지원하지 않는 작업이다. 가장 안전한 방법은 처음부터 `--control-plane-endpoint`를 지정하여 클러스터를 초기화하는 것이다. 운영 중 전환이 필요한 경우, etcd 백업(§ 4) 후 진행할 것.

### 3.2 처음부터 HA로 초기화하는 경우 (권장)

새 클러스터를 구축하거나 재구축할 때는 처음부터 HA를 고려하여 초기화한다.

```bash
# CP-1에서 실행
sudo kubeadm init \
  --control-plane-endpoint "k8s-api-lb-xxxx.elb.ap-northeast-2.amazonaws.com:6443" \
  --upload-certs \
  --apiserver-advertise-address=${CP1_IP} \
  --pod-network-cidr=192.168.0.0/16 \
  --service-cidr=172.16.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

> `--upload-certs`는 인증서를 kubeadm-certs Secret에 암호화하여 업로드한다. 이 Secret은 2시간 후 자동 삭제되므로, 2시간 내에 CP-2, CP-3을 조인해야 한다.

출력에서 **두 가지 join 명령**이 표시된다:

1. Control Plane 조인 명령 (`--control-plane --certificate-key ...`)
2. Worker 조인 명령 (기존과 동일)

### 3.3 CP-2, CP-3 조인

```bash
# CP-2에서 실행
sudo kubeadm join k8s-api-lb-xxxx.elb.ap-northeast-2.amazonaws.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <certificate-key> \
  --apiserver-advertise-address=${CP2_IP} \
  --cri-socket=unix:///run/containerd/containerd.sock

# CP-3에서 실행
sudo kubeadm join k8s-api-lb-xxxx.elb.ap-northeast-2.amazonaws.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <certificate-key> \
  --apiserver-advertise-address=${CP3_IP} \
  --cri-socket=unix:///run/containerd/containerd.sock
```

> 토큰이 만료된 경우 CP-1에서 재생성:
> ```bash
> sudo kubeadm token create --print-join-command
> # certificate-key도 재생성
> sudo kubeadm init phase upload-certs --upload-certs
> ```

### 3.4 조인 결과 검증

```bash
# 노드 상태 확인
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# k8s-cp-1      Ready    control-plane   30d   v1.31.x
# k8s-cp-2      Ready    control-plane   1m    v1.31.x
# k8s-cp-3      Ready    control-plane   30s   v1.31.x
# k8s-worker-1  Ready    <none>          30d   v1.31.x
# k8s-worker-2  Ready    <none>          30d   v1.31.x

# etcd 멤버 확인
kubectl -n kube-system exec -it etcd-k8s-cp-1 -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/peer.crt \
  --key /etc/kubernetes/pki/etcd/peer.key \
  member list -w table
# 3개 멤버, 모두 started 상태

# etcd 클러스터 건강 확인
kubectl -n kube-system exec -it etcd-k8s-cp-1 -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/peer.crt \
  --key /etc/kubernetes/pki/etcd/peer.key \
  endpoint health --cluster
```

### 3.5 Worker 노드 kubeconfig 업데이트

Worker 노드의 kubelet이 NLB 엔드포인트를 바라보도록 kubeconfig을 업데이트한다.

```bash
# 각 Worker 노드에서 실행
sudo sed -i 's|server: https://.*:6443|server: https://k8s-api-lb-xxxx.elb.ap-northeast-2.amazonaws.com:6443|' \
  /etc/kubernetes/kubelet.conf

sudo systemctl restart kubelet
```

### 3.6 NLB Target Group에 새 CP 등록

NLB Target Group에 CP-2, CP-3의 프라이빗 IP를 등록한다. Terraform으로 관리 중이면 코드에 추가 후 `terraform apply`.

---

## 4. etcd 백업

> etcd 백업은 CP 수와 무관하게 필수다. 1 CP 단계에서도 즉시 설정할 것.

### 4.1 수동 백업

```bash
# CP-1에서 실행 (어느 CP에서든 가능)
ETCDCTL_API=3 sudo etcdctl snapshot save /tmp/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key

# 스냅샷 검증
ETCDCTL_API=3 sudo etcdctl snapshot status /tmp/etcd-snapshot-*.db -w table
```

### 4.2 자동 백업 (systemd timer + S3)

#### 백업 스크립트

```bash
# /usr/local/bin/etcd-backup.sh (CP 노드에 생성)
#!/bin/bash
set -euo pipefail

BACKUP_DIR="/var/lib/etcd-backup"
S3_BUCKET="s3://doktori-etcd-backup"
RETENTION_DAYS=7
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
SNAPSHOT="${BACKUP_DIR}/etcd-snapshot-${TIMESTAMP}.db"

mkdir -p "${BACKUP_DIR}"

# 스냅샷 생성
ETCDCTL_API=3 etcdctl snapshot save "${SNAPSHOT}" \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key

# 스냅샷 검증
ETCDCTL_API=3 etcdctl snapshot status "${SNAPSHOT}" -w table

# S3 업로드
aws s3 cp "${SNAPSHOT}" "${S3_BUCKET}/${TIMESTAMP}/etcd-snapshot.db"

# 로컬 오래된 백업 삭제
find "${BACKUP_DIR}" -name "etcd-snapshot-*.db" -mtime +${RETENTION_DAYS} -delete

# S3 오래된 백업 삭제 (lifecycle policy 대신 수동)
aws s3 ls "${S3_BUCKET}/" | while read -r line; do
  dir_date=$(echo "$line" | awk '{print $2}' | tr -d '/')
  if [[ -n "$dir_date" ]] && [[ $(date -d "${dir_date:0:8}" +%s 2>/dev/null || echo 0) -lt $(date -d "-${RETENTION_DAYS} days" +%s) ]]; then
    aws s3 rm "${S3_BUCKET}/${dir_date}" --recursive
  fi
done

echo "[$(date)] etcd backup completed: ${SNAPSHOT}"
```

```bash
# 스크립트 권한 설정
sudo chmod +x /usr/local/bin/etcd-backup.sh
```

> **S3 Lifecycle Policy 권장:** 수동 삭제 대신 S3 버킷에 Lifecycle Policy를 설정하여 7일 후 자동 삭제하는 것이 더 안정적이다.

#### systemd timer

```ini
# /etc/systemd/system/etcd-backup.service
[Unit]
Description=etcd backup
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/etcd-backup.sh
User=root
```

```ini
# /etc/systemd/system/etcd-backup.timer
[Unit]
Description=etcd backup timer (every 1 hour)

[Timer]
OnCalendar=*:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now etcd-backup.timer

# 타이머 상태 확인
systemctl list-timers etcd-backup.timer

# 수동 실행 테스트
sudo systemctl start etcd-backup.service
journalctl -u etcd-backup.service --no-pager -l
```

### 4.3 백업 실패 알림

07 가이드의 Alertmanager를 활용하여 백업 실패를 감지한다. systemd 서비스 실패 시 알림을 보내려면:

```bash
# /usr/local/bin/etcd-backup-wrapper.sh
#!/bin/bash
if ! /usr/local/bin/etcd-backup.sh; then
  # Alertmanager API로 직접 알림 전송
  curl -XPOST http://<alertmanager-nodeport>/api/v2/alerts \
    -H "Content-Type: application/json" \
    -d '[{
      "labels": {"alertname": "EtcdBackupFailed", "severity": "critical"},
      "annotations": {"summary": "etcd backup failed on '$(hostname)'"}
    }]'
  exit 1
fi
```

---

## 5. etcd 복구

> 복구는 최후 수단이다. 가능하면 etcd 클러스터 자체의 자동 복구(멤버 교체)를 먼저 시도할 것.

### 5.1 단일 etcd 멤버 교체 (3 CP 환경)

CP 1대가 영구 장애일 때, 나머지 2대가 살아있으면 quorum이 유지되므로 스냅샷 복구 없이 멤버를 교체한다.

```bash
# 1. 장애 멤버 제거 (정상 CP에서 실행)
kubectl -n kube-system exec -it etcd-k8s-cp-1 -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/peer.crt \
  --key /etc/kubernetes/pki/etcd/peer.key \
  member remove <member-id>

# 2. 장애 노드의 K8s 리소스 정리
kubectl delete node k8s-cp-3

# 3. 새 CP 노드 프로비저닝 (§ 2.3과 동일)
# 4. 새 CP 노드 조인 (§ 3.3과 동일)
```

### 5.2 스냅샷 복구 (전체 etcd 손실)

모든 etcd 멤버가 손실되었을 때만 스냅샷 복구를 사용한다.

```bash
# 1. 모든 CP 노드에서 kube-apiserver, etcd 정지
# (static pod manifest 이동)
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/

# 2. 기존 etcd 데이터 백업 후 삭제
sudo mv /var/lib/etcd /var/lib/etcd.bak

# 3. S3에서 스냅샷 다운로드
aws s3 cp s3://doktori-etcd-backup/<timestamp>/etcd-snapshot.db /tmp/etcd-snapshot.db

# 4. 스냅샷 복구
sudo ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-snapshot.db \
  --data-dir /var/lib/etcd \
  --name k8s-cp-1 \
  --initial-cluster "k8s-cp-1=https://${CP1_IP}:2380,k8s-cp-2=https://${CP2_IP}:2380,k8s-cp-3=https://${CP3_IP}:2380" \
  --initial-cluster-token etcd-cluster-1 \
  --initial-advertise-peer-urls "https://${CP1_IP}:2380"

# 5. 각 CP에서 동일한 복구 실행 (--name과 --initial-advertise-peer-urls만 변경)

# 6. etcd 데이터 디렉토리 소유권 복원
sudo chown -R root:root /var/lib/etcd

# 7. static pod manifest 복원
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

# 8. etcd, kube-apiserver가 재시작될 때까지 대기 (1~2분)
sudo crictl ps | grep -E "etcd|kube-apiserver"

# 9. 클러스터 상태 확인
kubectl get nodes
kubectl get pods -A
```

> **복구 후 확인사항:**
>
> - 모든 노드가 Ready 상태인지 확인
> - 스냅샷 이후 생성된 리소스는 유실됨 — ArgoCD가 있다면 자동 sync로 복구됨
> - Secret이 스냅샷 시점의 값으로 돌아가므로, 이후 변경된 Secret은 수동 재적용 필요

---

## 6. kubeadm 클러스터 업그레이드

### 6.1 업그레이드 원칙

- **한 번에 하나의 마이너 버전**만 올린다 (예: 1.31 → 1.32). 건너뛰기 불가.
- **CP 먼저, Worker 나중에** 업그레이드한다.
- 3 CP 환경에서는 **한 번에 1 CP씩** 업그레이드한다.
- 업그레이드 전 반드시 **etcd 백업**(§ 4)을 실행한다.

### 6.2 업그레이드 전 확인

```bash
# 현재 버전 확인
kubectl get nodes
kubeadm version
kubelet --version

# 사용 가능한 업그레이드 버전 확인
sudo apt update
apt-cache madison kubeadm | head -5

# etcd 백업 실행
sudo /usr/local/bin/etcd-backup.sh
```

### 6.3 CP-1 업그레이드 (첫 번째 CP)

```bash
# 1. kubeadm 업그레이드
sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=1.32.0-1.1
sudo apt-mark hold kubeadm

# 2. 업그레이드 계획 확인
sudo kubeadm upgrade plan

# 3. 업그레이드 실행 (첫 번째 CP에서만 apply)
sudo kubeadm upgrade apply v1.32.0

# 4. kubelet, kubectl 업그레이드
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.32.0-1.1 kubectl=1.32.0-1.1
sudo apt-mark hold kubelet kubectl

# 5. kubelet 재시작
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# 6. 노드 상태 확인
kubectl get nodes
# k8s-cp-1의 VERSION이 v1.32.0으로 변경 확인
```

### 6.4 CP-2, CP-3 업그레이드 (나머지 CP)

```bash
# 각 CP에서 실행 (CP-1과 동일하나 apply 대신 node 사용)

# 1. kubeadm 업그레이드
sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=1.32.0-1.1
sudo apt-mark hold kubeadm

# 2. 노드 업그레이드 (apply가 아닌 node)
sudo kubeadm upgrade node

# 3. kubelet, kubectl 업그레이드
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.32.0-1.1 kubectl=1.32.0-1.1
sudo apt-mark hold kubelet kubectl

# 4. kubelet 재시작
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

### 6.5 Worker 노드 업그레이드

Worker는 한 번에 1대씩 drain → 업그레이드 → uncordon 순서로 진행한다.

```bash
# CP에서 실행: Worker-1 drain
kubectl drain k8s-worker-1 --ignore-daemonsets --delete-emptydir-data

# Worker-1에서 실행:
# 1. kubeadm 업그레이드
sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=1.32.0-1.1
sudo apt-mark hold kubeadm

# 2. 노드 설정 업그레이드
sudo kubeadm upgrade node

# 3. kubelet, kubectl 업그레이드
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.32.0-1.1 kubectl=1.32.0-1.1
sudo apt-mark hold kubelet kubectl

# 4. kubelet 재시작
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# CP에서 실행: Worker-1 uncordon
kubectl uncordon k8s-worker-1

# Worker-1 Ready 확인 후, Worker-2에 대해 동일하게 반복
```

> **PDB가 있으므로** drain 시 chat/api Pod가 한꺼번에 축출되지 않는다. 하지만 Worker 2대에서 1대를 drain하면 남은 1대에 모든 Pod가 집중되므로, 리소스 여유를 사전에 확인할 것.

### 6.6 업그레이드 후 검증

```bash
# 모든 노드 버전 확인
kubectl get nodes

# 시스템 Pod 정상 확인
kubectl get pods -n kube-system

# 워크로드 정상 확인
kubectl get pods -n prod
kubectl top nodes
kubectl top pods -n prod

# Calico 호환성 확인 (CNI 업그레이드 필요 여부)
kubectl get pods -n calico-system
```

---

## 7. 인증서 갱신

### 7.1 인증서 만료 확인

kubeadm이 생성하는 인증서는 기본 1년 만료이다.

```bash
# 모든 인증서 만료일 확인
sudo kubeadm certs check-expiration
```

출력 예시:

```text
CERTIFICATE                EXPIRES                  RESIDUAL TIME
admin.conf                 Mar 12, 2027 00:00 UTC   364d
apiserver                  Mar 12, 2027 00:00 UTC   364d
apiserver-etcd-client      Mar 12, 2027 00:00 UTC   364d
apiserver-kubelet-client   Mar 12, 2027 00:00 UTC   364d
controller-manager.conf    Mar 12, 2027 00:00 UTC   364d
etcd-healthcheck-client    Mar 12, 2027 00:00 UTC   364d
etcd-peer                  Mar 12, 2027 00:00 UTC   364d
etcd-server                Mar 12, 2027 00:00 UTC   364d
front-proxy-client         Mar 12, 2027 00:00 UTC   364d
scheduler.conf             Mar 12, 2027 00:00 UTC   364d

CERTIFICATE AUTHORITY   EXPIRES                  RESIDUAL TIME
ca                      Mar 10, 2036 00:00 UTC   9y
etcd-ca                 Mar 10, 2036 00:00 UTC   9y
front-proxy-ca          Mar 10, 2036 00:00 UTC   9y
```

> CA 인증서는 10년, 나머지는 1년이다. `kubeadm upgrade`를 실행하면 인증서가 자동 갱신된다. 1년 이내에 업그레이드하지 않으면 수동 갱신이 필요.

### 7.2 수동 인증서 갱신

```bash
# 모든 인증서 갱신 (각 CP 노드에서 실행)
sudo kubeadm certs renew all

# static Pod 재시작 (인증서 반영)
# kubeadm이 자동으로 재시작하지 않으므로 수동 트리거
sudo crictl pods --name kube-apiserver -q | xargs sudo crictl stopp
sudo crictl pods --name kube-controller-manager -q | xargs sudo crictl stopp
sudo crictl pods --name kube-scheduler -q | xargs sudo crictl stopp
sudo crictl pods --name etcd -q | xargs sudo crictl stopp
# kubelet이 자동으로 static Pod를 재생성

# 갱신 확인
sudo kubeadm certs check-expiration
```

### 7.3 kubectl kubeconfig 갱신

인증서 갱신 후 admin.conf도 갱신된다. kubectl을 사용하는 곳에 반영한다.

```bash
# CP 노드의 kubeconfig 업데이트
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 08 가이드에서 발급한 개발자 kubeconfig은 ServiceAccount 토큰 기반이므로
# 인증서 갱신과 무관하게 동작한다.
```

### 7.4 인증서 갱신 알림 자동화

만료 30일 전에 알림을 보내도록 cron을 설정한다.

```bash
# /usr/local/bin/check-cert-expiry.sh
#!/bin/bash
EXPIRY_THRESHOLD_DAYS=30

# apiserver 인증서 만료일 확인
EXPIRY_DATE=$(sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate | cut -d= -f2)
EXPIRY_EPOCH=$(date -d "${EXPIRY_DATE}" +%s)
NOW_EPOCH=$(date +%s)
DAYS_LEFT=$(( (EXPIRY_EPOCH - NOW_EPOCH) / 86400 ))

if [ "${DAYS_LEFT}" -lt "${EXPIRY_THRESHOLD_DAYS}" ]; then
  curl -XPOST http://<alertmanager-nodeport>/api/v2/alerts \
    -H "Content-Type: application/json" \
    -d "[{
      \"labels\": {\"alertname\": \"K8sCertExpiringSoon\", \"severity\": \"warning\"},
      \"annotations\": {\"summary\": \"K8s certificates expire in ${DAYS_LEFT} days on $(hostname)\"}
    }]"
fi
```

```bash
# crontab에 추가 (매일 9시 확인)
echo "0 9 * * * /usr/local/bin/check-cert-expiry.sh" | sudo tee -a /etc/crontab
```

---

## 8. 노드 교체 및 추가

### 8.1 Worker 노드 추가

```bash
# 1. EC2 프로비저닝 (01 가이드 § 3 참고, Worker 사양 동일)
# 2. 공통 설정 적용 (01 가이드 § 4)
# 3. 조인 토큰 생성 (CP에서 실행)
kubeadm token create --print-join-command

# 4. 새 Worker에서 조인
sudo kubeadm join <api-endpoint>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket=unix:///run/containerd/containerd.sock

# 5. NLB Target Group에 새 Worker 등록 (NodePort 트래픽 수신을 위해)
```

### 8.2 Worker 노드 제거

```bash
# 1. drain
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# 2. 노드 삭제
kubectl delete node <node-name>

# 3. NLB Target Group에서 제거
# 4. EC2 인스턴스 종료
```

### 8.3 NLB Target Group 자동화

노드 추가/제거 시 NLB Target Group을 수동 업데이트하는 것은 실수가 발생하기 쉽다. Lambda + EventBridge로 자동화할 수 있다.

```text
[EC2 상태 변경 이벤트] → [EventBridge Rule] → [Lambda]
                                                  ↓
                                        Target Group 등록/해제
```

> 현재 규모(Worker 2~3대)에서는 수동 관리로 충분하다. Worker가 4대 이상으로 늘어나면 자동화를 검토한다.

---

## 9. 트러블슈팅

### etcd 멤버 join 실패: "member already exists"

```bash
# 이전 시도의 잔여 데이터 삭제 후 재시도
sudo rm -rf /var/lib/etcd
sudo kubeadm reset --cri-socket=unix:///run/containerd/containerd.sock
# 이후 kubeadm join 재실행
```

### CP join 후 etcd가 CrashLoopBackOff

```bash
# etcd 로그 확인
sudo crictl logs $(sudo crictl ps -a --name etcd -q | head -1)

# 흔한 원인: 방화벽(SG)에서 2379-2380 포트가 차단됨
# Master SG에서 self 인바운드 2379-2380 허용 확인
```

### kubeadm upgrade 중 "etcd cluster is not healthy"

```bash
# etcd 건강 상태 확인
kubectl -n kube-system exec -it etcd-k8s-cp-1 -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/peer.crt \
  --key /etc/kubernetes/pki/etcd/peer.key \
  endpoint health --cluster

# 장애 멤버가 있다면 § 5.1(멤버 교체) 후 업그레이드 재시도
```

### Worker drain 시 Pod가 축출되지 않음

```bash
# PDB 상태 확인
kubectl get pdb -n prod

# PDB minAvailable이 현재 Running Pod 수와 같으면 drain 차단됨
# 다른 Worker에서 충분한 Pod가 Running인지 확인 후 drain
```

---

## 10. 체크리스트

### HA 전환

- [ ] NLB(내부) 생성 및 6443 리스너 설정
- [ ] CP-2, CP-3 EC2 프로비저닝 + 공통 설정
- [ ] CP-2, CP-3 조인 (`kubeadm join --control-plane`)
- [ ] `kubectl get nodes` — 3 CP 모두 Ready
- [ ] etcd member list — 3 멤버 모두 started
- [ ] Worker kubelet.conf — API 엔드포인트 NLB로 변경

### etcd 백업

- [ ] 수동 스냅샷 생성 및 검증 성공
- [ ] S3 버킷 생성 (`doktori-etcd-backup`)
- [ ] 백업 스크립트 동작 확인
- [ ] systemd timer 활성화 (`systemctl list-timers`)
- [ ] S3에 스냅샷 업로드 확인

### 인증서

- [ ] `kubeadm certs check-expiration` 실행
- [ ] 인증서 만료 알림 스크립트 설정

---

## 10. 발생한 이슈 기록

| 날짜 | 이슈 | 원인 | 해결 |
| --- | --- | --- | --- |
| | | | |

---

## 의논 필요 사항

### 1. HA 전환 시점

**현황:** 현재 1 CP로 운영 중. CP 장애 시 제어면이 중단된다.

**선택지:**

- **A. 즉시 전환:** 추가 비용 ~$53/월. 제어면 안정성 확보.
- **B. chat/api 검증 완료 후 전환:** 현재는 1 CP로 검증하고, 안정성 확인 후 HA로 확장.
- **C. 새 클러스터로 구축:** 처음부터 `--control-plane-endpoint`로 초기화. 가장 깔끔하지만 재구축 비용 발생.

**권장:** B → C 순서. 현재 검증 단계에서는 1 CP로 운영하되, 프로덕션 전환 시 새 클러스터를 HA로 초기화하는 것이 가장 안전하다.

### 2. etcd 백업 S3 버킷 설정

**결정 필요:**

- 버킷 이름 및 리전
- IAM 권한: CP 노드의 Instance Profile에 S3 PutObject 권한 추가 필요
- 암호화: S3 SSE-S3 또는 SSE-KMS

### 3. Cluster Autoscaler 도입 여부

**현황:** Worker 2대 고정. HPA로 Pod 수는 자동 조절되지만, 노드 리소스가 부족하면 Pod가 Pending 상태에 빠진다.

**선택지:**

- **A. 수동 증설:** `kubectl top nodes`로 모니터링, 필요 시 수동 추가. 현재 규모에 적합.
- **B. Cluster Autoscaler:** ASG와 연동하여 자동 노드 증설. kubeadm에서는 추가 설정 필요 (cloud-provider 플래그, ASG 태그).
- **C. Karpenter:** EKS 전용이므로 kubeadm에서는 사용 불가.

**권장:** A. 현재 Worker 2대에서 api 4 + chat 4 = 최대 8 Pod를 감당할 수 있으므로, 수동 관리로 충분하다. 트래픽이 예상을 초과하면 Worker를 1대 추가(§ 8.1)하는 것이 가장 단순하다.
