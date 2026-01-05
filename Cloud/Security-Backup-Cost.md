# Security / Backup / Cost

## Overview
보안, 백업, 비용 관리 정책 및 베스트 프랙티스입니다.

---

## Security

### Authentication & Authorization

#### API Authentication
- **방법**: JWT (JSON Web Token)
- **만료 시간**:
  - Access Token: 15분
  - Refresh Token: 7일
- **저장**:
  - Access Token: 메모리
  - Refresh Token: HttpOnly Cookie (Secure, SameSite)

#### Authorization
- **모델**: RBAC (Role-Based Access Control)
- **역할**:
  - `admin`: 전체 권한
  - `user`: 일반 사용자 권한
  - `guest`: 읽기 전용

#### Service-to-Service Auth
- **방법**: Service Account + API Key
- **저장**: AWS Secrets Manager / HashiCorp Vault
- **교체 주기**: 90일

### Secrets Management

#### Secrets 종류
- Database credentials
- API keys (외부 서비스)
- JWT signing keys
- Encryption keys

#### 저장소
- **AWS Secrets Manager**: 프로덕션 시크릿
- **Environment Variables**: 개발/스테이징 (암호화된 저장소에서 주입)
- **절대 금지**: 코드 내 하드코딩, Git에 커밋

#### Rotation Policy
- **Database Password**: 90일마다 자동 교체
- **API Keys**: 90일마다 수동 교체
- **JWT Signing Key**: 180일마다 교체

### Network Security

#### VPC Configuration
```
Internet
    ↓
ALB (Public Subnet)
    ↓
API Servers (Private Subnet)
    ↓
Database (Private Subnet - isolated)
```

#### Security Groups
- **ALB**: 80, 443 from 0.0.0.0/0
- **API Servers**: 8080 from ALB only
- **Database**: 5432 from API Servers only

#### WAF Rules
- SQL Injection 방어
- XSS 방어
- Rate limiting (IP당 1000 req/min)
- GeoIP blocking (필요시)

### Data Security

#### Encryption at Rest
- **Database**: AES-256 암호화
- **S3**: Server-Side Encryption (SSE-S3)
- **EBS Volumes**: 암호화 활성화

#### Encryption in Transit
- **HTTPS**: TLS 1.2+ 필수
- **Database Connection**: SSL/TLS 강제
- **Internal Services**: mTLS (mutual TLS) 권장

#### Data Classification
| Level | 설명 | 예시 | 보안 요구사항 |
|-------|------|------|---------------|
| **Critical** | 매우 민감한 개인정보 | 비밀번호, 카드번호 | 암호화 + 마스킹 + 감사 로그 |
| **Sensitive** | 개인정보 | 이메일, 전화번호 | 암호화 + 접근 제어 |
| **Internal** | 내부 데이터 | 로그, 메트릭 | 접근 제어 |
| **Public** | 공개 가능 | 공지사항 | 무 |

### Compliance & Auditing

#### Security Checklist
- [ ] 최소 권한 원칙 적용
- [ ] 모든 시크릿 암호화 저장
- [ ] HTTPS 강제
- [ ] 정기 보안 패치 (월 1회)
- [ ] 취약점 스캔 (분기 1회)

#### Audit Logs
- 로그인/로그아웃 이벤트
- 권한 변경
- 데이터 접근 (민감 정보)
- 시스템 설정 변경

#### Retention
- **보안 로그**: 1년
- **접근 로그**: 90일

---

## Backup

### Backup Strategy

#### Database Backups
- **Full Backup**: 매일 02:00 AM (KST)
- **Incremental Backup**: 6시간마다
- **Retention**:
  - Daily: 7일
  - Weekly: 4주
  - Monthly: 3개월
- **저장 위치**: S3 (다른 리전에 복제)

#### Application Data Backups
- **User Uploads**: S3 versioning 활성화
- **Configuration**: Git으로 버전 관리
- **Secrets**: Secrets Manager 자동 백업

#### Infrastructure as Code
- **Terraform State**: S3 + versioning
- **K8s Manifests**: Git 저장소
- **Docker Images**: ECR (태그 보관)

### Disaster Recovery

#### RTO & RPO
- **RTO** (Recovery Time Objective): 1시간
- **RPO** (Recovery Point Objective): 6시간

#### DR Plan
1. **데이터베이스 복구**: 최근 백업에서 복원
2. **인프라 재구성**: Terraform으로 재생성
3. **애플리케이션 배포**: CI/CD 파이프라인 재실행
4. **검증**: 헬스체크 및 스모크 테스트

#### DR Drill
- **주기**: 분기 1회
- **목적**: DR 절차 검증 및 개선

### Backup Verification
- **주기**: 주 1회 랜덤 백업 복구 테스트
- **자동화**: 스크립트로 자동 검증
- **알림**: 실패 시 즉시 알림

---

## Cost Management

### Cost Allocation

#### Tagging Strategy
모든 리소스에 태그 적용:
```yaml
Environment: production | staging | development
Service: api | database | frontend
Team: backend | frontend | devops
CostCenter: engineering
```

#### Cost Categories
- **Compute**: EC2, Lambda, Fargate
- **Storage**: S3, EBS
- **Database**: RDS, DynamoDB
- **Network**: Data Transfer, ALB
- **Monitoring**: CloudWatch, X-Ray

### Cost Optimization

#### Compute Optimization
- **Right Sizing**: 월 1회 사용률 검토, 과도한 리소스 축소
- **Reserved Instances**: 안정적 워크로드 (예상 50% 절감)
- **Spot Instances**: 배치 작업, 개발 환경 (예상 70% 절감)
- **Auto Scaling**: 트래픽 패턴에 맞춰 자동 확장/축소

#### Storage Optimization
- **S3 Lifecycle Policy**:
  - 30일 후 → Infrequent Access
  - 90일 후 → Glacier
  - 365일 후 → Deep Archive
- **EBS Snapshots**: 오래된 스냅샷 자동 삭제
- **Unused Resources**: 미사용 볼륨 정기 삭제

#### Database Optimization
- **쿼리 최적화**: 느린 쿼리 개선
- **Connection Pooling**: 불필요한 연결 감소
- **Read Replicas**: 읽기 부하 분산
- **캐싱**: Redis/ElastiCache로 DB 부하 감소

#### Network Optimization
- **CDN**: CloudFront로 정적 파일 캐싱
- **Region Selection**: 사용자와 가까운 리전 선택
- **VPC Endpoint**: S3, DynamoDB 등 AWS 서비스 접근 시 인터넷 게이트웨이 우회

### Cost Monitoring

#### Budgets & Alerts
- **월 예산**: $X,XXX
- **알림 임계값**:
  - 50% 도달 시: 팀 알림
  - 80% 도달 시: 매니저 알림
  - 100% 도달 시: 긴급 검토

#### Cost Anomaly Detection
- AWS Cost Anomaly Detection 활성화
- 비정상 비용 증가 시 자동 알림

#### Monthly Cost Review
- **일정**: 매월 첫째 주 금요일
- **참석자**: DevOps, 백엔드 리드
- **리뷰 내용**:
  - 월별 비용 추이
  - 예산 대비 실제 비용
  - 비용 증가 원인 분석
  - 최적화 기회 식별

### Cost Dashboards
1. **전체 비용 대시보드**: 서비스별, 환경별 비용
2. **리소스별 비용**: 상위 10개 비용 항목
3. **예산 추적**: 실시간 예산 사용률

### Cost Optimization Checklist
- [ ] 미사용 리소스 정리 (EC2, EBS, EIP 등)
- [ ] Auto Scaling 정책 최적화
- [ ] Reserved Instance 구매 검토
- [ ] S3 Lifecycle 정책 적용
- [ ] CloudWatch 로그 보관 기간 최적화
- [ ] 불필요한 모니터링 지표 제거

---

## 관련 문서
- [Service Overview](Service-Overview.md)
- [Observability](Observability.md)
- [Incident & Postmortem](Incident-Postmortem.md)
