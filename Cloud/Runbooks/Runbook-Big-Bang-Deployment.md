# **🛠 Runbook (실행용 / 체크리스트형)**

> 문서 목적
>
> 누구든 이 문서만 보고
> **같은 방식으로 배포**

---

## **Runbook: Big Bang Deployment (단일 인스턴스)**

<img width="933" height="519" alt="스크린샷 2026-01-06 오후 2 43 26" src="https://github.com/user-attachments/assets/80f8303b-9344-40e1-b3e5-8e0c3913e66a" />

### **대상 환경**

- **단일 EC2 인스턴스**에 모든 컴포넌트 배포
  - Backend API 서버 (Spring Boot, Port 8080)
  - Frontend SSR 서버 (Next.js, Port 3000)
  - Nginx 리버스 프록시 (Port 80)

### **아키텍처 개요**
```
[사용자] → [Nginx :80]
              ├─ /api/* → [Backend :8080]
              └─ /* → [Frontend :3000]
```

## **0. 역할 및 책임 (R&R)**
배포 실패 시 골든타임을 놓치지 않기 위해 역할과 책임을 분리합니다.

| 역할 | 담당자 | 책임 및 권한 |
|------|--------|-------------|
| 배포 수행자 (Operator) | 당번 개발자 or 클라우드 담당자 | 배포 스크립트 실행<br>로그 실시간 모니터링<br>1차 기능 테스트 수행 |
| 배포 책임자 (Commander) | 팀장 or 클라우드 담당자 | 배포 시작 승인 (Go/No-Go 결정)<br>장애 발생 시 롤백 결정권 (최종 판단)<br>대외 공지 (디스코드 등) |

> 롤백 원칙: 배포 후 5분 이내에 서비스가 정상화되지 않으면, 원인 파악을 중단하고 책임자의 지시에 따라 즉시 롤백한다.

---

## **1. 통합 배포 (Backend + Frontend + Nginx)**

### 1.0. 최초 환경 설정 (서버 초기 구성 시 1회만 실행)

<details>
<summary>📦 초기 설정 펼치기</summary>

#### 1) Nginx 설치 및 설정
```bash
# Nginx 설치
sudo apt update
sudo apt install nginx -y

# 설정 파일 복사
sudo cp /path/to/nginx.conf /etc/nginx/sites-available/doctori
sudo ln -s /etc/nginx/sites-available/doctori /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default  # 기본 설정 제거

# 설정 검증 및 재시작
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

#### 2) Backend 디렉토리 설정
```bash
cd /home/ubuntu/doctori-backend
chmod +x application.sh
cp /path/to/backend-Makefile Makefile  # Backend Makefile 복사
cp .env.example .env                   # 환경변수 파일 생성 후 수정
```

#### 3) Frontend PM2 설정
```bash
cd /home/ubuntu/doctori-frontend
npm install pm2 -g
pm2 startup  # 부팅 시 자동 시작 설정
pm2 save
```

#### 4) 루트 Makefile 설정 (통합 배포용)
```bash
# 서버 루트에 통합 Makefile 복사
sudo cp /path/to/Makefile /home/ubuntu/Makefile
cd /home/ubuntu
make help  # 명령어 확인
```

</details>

---

### 1.1. 배포 전 체크리스트 (Pre-Deploy)

#### 로컬 환경
- [ ] main 브랜치 최신 상태 확인 (`git pull origin main`)
- [ ] 로컬 빌드 및 테스트 통과 확인
  - Backend: `./gradlew clean build test`
  - Frontend: `npm run build`

#### 서버 환경
- [ ] SSH 접속 가능 확인
- [ ] 디스크 용량 확인 (`df -h` → 최소 5GB 이상 여유 필요)
- [ ] 환경변수 파일 확인
  - Backend: `/home/ubuntu/doctori-backend/.env`
  - Frontend: `/home/ubuntu/doctori-frontend/.env.production`

#### 승인 및 공지
- [ ] 배포 책임자 승인 획득
- [ ] 디스코드 #deploy 채널 공지
  ```
  🚀 통합 배포 시작 (예상 5~7분)
  - 배포자: [이름]
  - 타겟: Backend + Frontend + Nginx
  - 예상 다운타임: ~30초
  ```

---

### **1.2. 통합 배포 절차 (Deploy Steps)**

#### 배포 명령어 (Makefile 기반)

1. SSH 접속
    ```bash
    ssh -i ~/.ssh/deploy-key.pem ubuntu@server-ip
    cd /home/ubuntu
    ```

2. 통합 배포 실행 (한 줄 명령어)
    ```bash
    make deploy
    ```

    **자동 수행 작업**:
    - [1/3] Backend: Git 백업 → Pull → Build → 재시작 (Health Check 포함)
    - [2/3] Frontend: PM2 재시작 → Health Check
    - [3/3] Nginx: 설정 검증 → Reload

3. 실시간 로그 모니터링 (별도 터미널)
    ```bash
    # Backend 로그
    make logs

    # Frontend 로그
    make logs-fe

    # Nginx 에러 로그
    make logs-nginx
    ```

#### 개별 배포 (문제 발생 시)

```bash
# Backend만 배포
make backend

# Frontend만 재시작
make frontend

# Nginx만 Reload
make nginx

# 전체 상태 확인
make status
```

---

### **1.3. 배포 후 체크리스트 (Post-Deploy)**

#### 자동 Health Check (스크립트 내장)
- [x] Backend Health Check (http://localhost:8080/health)
- [x] Frontend Health Check (http://localhost:3000)

#### 수동 검증 필수
- [ ] **외부 접속 확인**
  ```bash
  curl http://server-ip/api/health  # Backend 확인
  curl http://server-ip/            # Frontend 확인
  ```

- [ ] **주요 기능 테스트**
  - [ ] 로그인 API 호출 성공
  - [ ] 메인 페이지 렌더링 정상
  - [ ] API → DB 연결 정상 (회원 목록 조회 등)

- [ ] **전체 상태 확인 (한 번에)**
  ```bash
  make status
  ```

  개별 확인이 필요한 경우:
  ```bash
  # Backend 로그 에러 확인
  make logs | grep -i error

  # Frontend 로그 확인
  make logs-fe --err

  # Nginx 에러 로그
  make logs-nginx
  ```

#### 배포 완료 공지
```
✅ 배포 완료
- Backend: v1.2.3 (Commit: abc1234)
- Frontend: v1.2.3 (Commit: def5678)
- 다운타임: 약 25초
- 이상 없음
```

---

### **1.4. 롤백 절차 (Rollback)**

#### 상황 판단 기준
- [ ] Health Check 실패 (30초 이상)
- [ ] 5xx 에러 발생률 > 5%
- [ ] 주요 API 응답 불가
- [ ] 책임자의 롤백 결정

#### 즉시 롤백 실행 (한 줄 명령어)
```bash
ssh -i ~/.ssh/deploy-key.pem ubuntu@server-ip
cd /home/ubuntu
make rollback
```

**롤백 동작**:
1. [1/3] Backend: `deploy-backup` Git 태그로 복원 → 재빌드 → 재시작
2. [2/3] Frontend: PM2 재시작
3. [3/3] Nginx: 설정 검증 → Reload

#### 롤백 확인
```bash
# 전체 상태 확인
make status

# Health Check 재확인
curl http://server-ip/api/health
curl http://server-ip/

# 로그 확인
make logs
```

#### 장애 공지
```
⚠️ 배포 실패 - 롤백 완료
- 원인: [간단한 설명]
- 복구 시간: [mm:ss]
- 현재 버전: [이전 버전]
- 조치: 로컬 환경에서 원인 분석 중
```

---

## **2. 프론트엔드 로컬 빌드 배포 (선택적)**

### 2.1. 사용 시나리오
- Frontend만 급하게 배포해야 할 때
- 서버에서 빌드가 불가능할 때 (메모리 부족 등)

### 2.2. 배포 절차 (로컬 → 서버)

1. 로컬에서 빌드
    ```bash
    cd ~/doctori-frontend
    git pull origin main
    npm run build  # .next/standalone 생성 확인
    ```

2. 원격 배포 실행
    ```bash
    make ship
    ```
    - **동작**: rsync로 파일 전송 → 서버 PM2 재시작

3. 접속 테스트
    ```bash
    curl http://server-ip/
    ```

### 2.3. 롤백
```bash
# 로컬에서 이전 커밋으로 이동 후 재배포
git checkout HEAD^
make ship
```

---

## **3. 장애 대응 (Troubleshooting)**

| 상황 | 대상 | 증상 | 1차 조치 | 2차 조치 |
|------|------|------|---------|---------|
| **서버 기동 실패** | BE | `make logs`에 Exception 출력 | 1. `make logs` 에러 원인 확인<br>2. `.env` 파일 DB 정보 확인<br>3. 포트 충돌: `lsof -i:8080` | `make rollback` |
| **502 Bad Gateway** | Nginx | 페이지 접속 불가 | 1. `make status` 프로세스 확인<br>2. `make nginx` 재시작<br>3. `make logs-nginx` 확인 | `make backend && make frontend` |
| **504 Gateway Timeout** | BE/FE | API 응답 지연 | 1. DB 커넥션 확인<br>2. `make logs` Slow Query 확인<br>3. `htop` CPU/메모리 확인 | 서버 리소스 증설 또는 `make rollback` |
| **CSS/이미지 깨짐** | FE | 404 에러, 엑박 | 1. `.next/static` 폴더 확인<br>2. Nginx 캐시 클리어<br>3. 브라우저 캐시 클리어 | `make frontend` 재배포 |
| **포트 충돌** | BE | "Port 8080 already in use" | 1. `cd ~/doctori-backend && make status`<br>2. `make stop && make start`<br>3. `lsof -i:8080` | `pkill -9 -f doctori-backend` 강제 종료 |
| **PM2 프로세스 다운** | FE | Frontend 접속 불가 | 1. `make status` 확인<br>2. `make frontend` 재시작<br>3. `make logs-fe` 확인 | PM2 초기화 후 재시작 |
| **Nginx 설정 오류** | Nginx | "nginx: configuration file test failed" | 1. `make nginx` 에러 확인<br>2. `/etc/nginx/sites-available/doctori` 백업 복원 | 이전 설정으로 복원 후 `make nginx` |

---

## **4. 모니터링 및 로그 확인**

### Makefile 명령어로 통합 관리

```bash
# 전체 서비스 상태 확인 (Backend + Frontend + Nginx + 시스템)
make status

# 실시간 로그 확인
make logs        # Backend 로그
make logs-fe     # Frontend 로그
make logs-nginx  # Nginx 에러 로그
```

### 개별 모니터링 (필요 시)
```bash
# 시스템 리소스
htop

# 디스크 사용량
df -h

# 네트워크 포트 상태
sudo netstat -tlnp | grep -E '(80|3000|8080)'
```

### 로그 파일 위치
| 컴포넌트 | 로그 경로 | Makefile 명령어 |
|---------|----------|----------------|
| Backend | `/home/ubuntu/doctori-backend/nohup.out` | `make logs` |
| Frontend | PM2 관리 | `make logs-fe` |
| Nginx Error | `/var/log/nginx/doctori-error.log` | `make logs-nginx` |

---

## **5. 컴포넌트별 주의사항**

### 🔵 Backend (Spring Boot)

#### 환경변수 관리
```bash
# .env 파일 필수 항목
DB_HOST=localhost
DB_PORT=3306
DB_NAME=doctori
DB_USERNAME=app_user
DB_PASSWORD=********
JWT_SECRET=********
```

**주의사항**:
- ❗ `.env` 파일이 없으면 애플리케이션이 시작되지 않음
- ❗ DB 접속 정보 오류 시 Health Check 실패
- ❗ `build/libs/app.jar` 경로가 실제 생성된 JAR 파일명과 일치해야 함
  - Gradle 빌드 시: `build/libs/[프로젝트명]-[버전].jar`
  - `application.sh`와 Makefile에서 경로 통일 필요

#### Graceful Shutdown
- Spring Boot Actuator의 `/actuator/shutdown` 엔드포인트는 **비활성화 권장**
- `application.sh`의 SIGTERM을 통한 종료 방식 사용
- 최대 10초 대기 후 SIGKILL 강제 종료

#### 포트 충돌 방지
```bash
# 배포 전 확인
lsof -i:8080

# 좀비 프로세스 정리
pkill -9 -f doctori-backend
```

---

### 🟢 Frontend (Next.js)

#### next.config.js 필수 설정
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',  // ✅ 필수! 서버 배포용 빌드
  reactStrictMode: true,

  // 환경변수 노출 (클라이언트에서 접근 가능)
  env: {
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
  },
}

module.exports = nextConfig
```

**주의사항**:
- ❗ `output: 'standalone'` 없으면 서버 배포 불가
- ❗ `.next/standalone` 폴더가 생성되지 않으면 빌드 실패
- ❗ 정적 파일 누락 시 CSS/이미지 깨짐 발생

#### 환경변수 우선순위
1. `.env.production` (배포 환경)
2. `.env.local` (로컬 개발)
3. `.env` (기본값)

**운영 서버 배포 시**:
```bash
# .env.production 예시
NEXT_PUBLIC_API_URL=http://server-ip/api
NODE_ENV=production
```

#### PM2 재시작 시 메모리 증가 현상
```bash
# 메모리 제한 설정 (권장)
pm2 start server.js --name doctori-front --max-memory-restart 500M
```

#### SSR 타임아웃 주의
- Nginx의 `proxy_read_timeout`이 짧으면 504 에러 발생
- 권장값: 10~30초 (페이지 복잡도에 따라 조정)

---

### 🔶 Nginx

#### 리버스 프록시 주의사항
```nginx
# ❌ 잘못된 설정
location /api {
    proxy_pass http://localhost:8080;  # /api가 두 번 붙음
}

# ✅ 올바른 설정
location /api/ {
    proxy_pass http://localhost:8080/api/;  # 슬래시 위치 중요
}
```

#### 정적 파일 캐싱 전략
```nginx
# Next.js _next/static은 immutable (변경되지 않음)
location /_next/static/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# 일반 페이지는 캐싱 하지 않음 (SSR)
location / {
    proxy_pass http://localhost:3000;
    add_header Cache-Control "no-cache";
}
```

#### 설정 변경 후 반드시 검증
```bash
# 설정 파일 문법 검사
sudo nginx -t

# ❌ 검증 없이 restart하면 서비스 다운 위험
sudo systemctl restart nginx  # 위험!

# ✅ reload 사용 (기존 연결 유지)
sudo systemctl reload nginx   # 안전
```

#### Client Body Size 제한
```nginx
# 파일 업로드 크기 제한
client_max_body_size 10M;  # 기본값 1MB → 업로드 실패 원인
```

#### WebSocket 지원 (필요 시)
```nginx
location /ws/ {
    proxy_pass http://localhost:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 86400;  # 24시간
}
```

---

### 🛡️ 보안 주의사항

#### 환경변수 파일 보호
```bash
# .env 파일 권한 설정
chmod 600 .env
chown ubuntu:ubuntu .env

# Git에 절대 커밋 금지
echo ".env" >> .gitignore
```

#### Nginx 보안 헤더
```nginx
# HTTPS 사용 시 필수
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

#### 방화벽 설정
```bash
# UFW 방화벽 설정
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 22/tcp    # SSH
sudo ufw enable

# 내부 포트는 외부 접근 차단 (8080, 3000)
```

---

## **6. 배포 파일 구조**

```
/home/ubuntu/
├── Makefile                    # ✅ 통합 배포 Makefile (루트)
│
├── doctori-backend/
│   ├── Makefile                # Backend 배포 자동화
│   ├── application.sh          # Backend 프로세스 관리
│   ├── .env                    # 환경변수 (Git 미포함)
│   ├── app.pid                 # 프로세스 ID
│   └── nohup.out               # 애플리케이션 로그
│
└── doctori-frontend/
    ├── .next/
    │   ├── standalone/         # 서버 실행 파일
    │   └── static/             # 정적 에셋
    ├── public/                 # 퍼블릭 파일
    └── .env.production         # 운영 환경변수

/etc/nginx/
└── sites-available/
    └── doctori                 # Nginx 설정 파일

/var/log/nginx/
├── doctori-access.log          # 접속 로그
└── doctori-error.log           # 에러 로그
```

### 모든 명령어는 `/home/ubuntu`에서 실행
```bash
cd /home/ubuntu

make help       # 사용 가능한 명령어 확인
make deploy     # 전체 배포
make rollback   # 전체 롤백
make status     # 상태 확인
```

---

## **7. 참고 문서**

- [ADR-001: Big Bang Deployment 전략](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Cloud/ADRs/ADR-001-Big-Bang)
- [Scripts 디렉토리](../Scripts/) - 모든 배포 스크립트 원본
- [Next.js Deployment Documentation](https://nextjs.org/docs/deployment)
- [Nginx Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
