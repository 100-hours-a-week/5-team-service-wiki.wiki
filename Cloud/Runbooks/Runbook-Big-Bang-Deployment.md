# **🛠 Runbook (실행용 / 체크리스트형)**

> 문서 목적
> 
> 누구든 이 문서만 보고
> **같은 방식으로 배포**

---

## **Runbook: Big Bang Deployment**

### **대상**

- Backend API 서버
- Frontend 정적 파일 서버

## **0. 역할 및 책임 (R&R)**
배포 실패 시 골든타임을 놓치지기 않기 위해 역할과 책임을 분리합니다.

| 역할 | 담당자 | 책임 및 권한 |
|------|--------|-------------|
| 배포 수행자 (Operator) | 당번 개발자 or 클라우드 담당자 | 배포 스크립트 실행<br>로그 실시간 모니터링<br>1차 기능 테스트 수행 |
| 배포 책임자 (Commander) | 팀장 or 클라우드 담당자 | 배포 시작 승인 (Go/No-Go 결정)<br>장애 발생 시 롤백 결정권 (최종 판단)<br>대외 공지 (디스코드 등) |

> 롤백 원칙: 배포 후 5분 이내에 서비스가 정상화되지 않으면, 원인 파악을 중단하고 책임자의 지시에 따라 즉시 롤백한다.

---

## **1. 백엔드 배포**

### 1.1. 배포 전 체크리스트 (Pre-Deploy)
- [ ] (로컬) 최신상태 main 브랜치 빌드 및 테스트 통과 확인
- [ ] (서버) application.yml / .env 변경 사항 확인
- [ ] 책임자 승인 획득
- [ ] 디스코드 #deploy 채널 공지: "🚀 백엔드 배포 시작 (예상 5분)"

---

### **1.2. 배포 절차 (Deploy Steps)**

1. 운영 서버 SSH 접속
    ```
    ssh -i key.pem ubuntu@backend-server-ip
    ```
2. 기존 프로세스 종료
    ```
    cd ~/doctory-backend
    ```
3. 배포 실행
    - 동작: 백업태그 생성 → git pull → build → stop → start
    ```
    make deploy
    ```
4. 로그 확인

    ```
    make logs
    ```

---

### **1.3. 배포 후 체크리스트 (Post-Deploy)**

- [ ] 서버 프로세스 정상 기동
- [ ] Health Check API 200 OK
- [ ] 주요 API 1~2개 호출 테스트
- [ ] 에러 로그 없음 확인

---

### **1.4. 롤백 절차 (Rollback)**

- 상황: 서버가 뜨지 않거나 치명적 버그 발생 시
- 실행:
    ```
    make rollback
    ```
    - 동작: 프로세스 종료 → 직전 백업 태그(deploy-backup)로 git reset --hard → 재빌드 → 시작

- 복구 확인: 
    ```
    make logs
    ```
- 장애 공지: Discord 알림 ("배포 실패. 롤백 조치 완료")
---

## **2. 프론트엔드 배포**

### 2.1. 배포 전 체크리스트 (Pre-Deploy)
- [ ] (로컬) npm run build 정상 완료 확인
- [ ] (로컬) .env.production 파일 내 API URL 확인
- [ ] next.config.js에 output: 'standalone' 설정 확인
- [ ] 디스코드 #deploy 채널 공지: "🚀 프론트엔드 배포 시작"

### 2.2. 배포 절차 (Deploy Steps)
1. 로컬 프로젝트 경로 이동
    ```
    cd ~/dogtori-frontend
    git pull origin main
    ```
2. 원터치 배포 실행 (로컬에서 실행)
- 동작: 로컬 빌드 → 서버로 파일 전송(.next/standalone, static, public) → 서버 PM2 재시작
    ```
    make ship
    ```
3. 접속 테스트
- 브라우저에서 운영 URL 접속 확인

### 2.3. 롤백 절차 (Rollback)
  
전략: 로컬 코드를 이전으로 되돌린 후 다시 빌드해서 덮어씌움

실행: <br>
1. 이전 버전으로 이동 (로컬)

        ```
        git checkout HEAD^  # 또는 특정 커밋 해시
        ```

2. 재배포 (로컬)

        ```
        make ship
        ```

---
## **3.장애 대응 (Troubleshooting)**

| 상황 | 대상 | 증상 및 조치 |
|------|--------|-------------|
| 서버 기동 실패 | BE | 증상: make logs에 Error 출력<br>조치: make rollback 즉시 실행 후 로컬에서 원인 분석 |
| 502 Bad Gateway | FE | 증상: 페이지 접속 불가<br>조치: 서버 접속 후 pm2 logs 확인 → pm2 restart ktb-front 시도 |
| 스타일/이미지 깨짐 | FE | 증상: CSS 404, 이미지 엑박<br>조치: 정적 파일 전송 누락 가능성. make deploy만 다시 실행 |
| 포트 충돌 | BE | 증상: "Port 8080 already in use"<br>조치: pkill -f java 로 좀비 프로세스 정리 후 make start |
---

## 부록: Makefile 명세
배포 자동화를 위해 아래 스크립트가 각 환경에 구성되어 있어야 합니다.

1. Backend Makefile (운영 서버에 위치)
    ```
    APP_NAME := doctori-backend
    BACKUP_TAG := deploy-backup

    deploy: backup update build stop start
    rollback: stop restore build start

    backup:
        @git tag -d $(BACKUP_TAG) 2>/dev/null || true
        @git tag $(BACKUP_TAG)
    update:
        git pull origin main
    restore:
        git reset --hard $(BACKUP_TAG)
    build:
        ./gradlew clean build -x test
    stop:
        pkill -f $(APP_NAME) || true
    start:
        nohup java -jar build/libs/app.jar &
    logs:
        tail -f nohup.out
    ```
2. Frontend Makefile (로컬 프로젝트에 위치)
    ```
    DEPLOY_SERVERS ?= ubuntu@front-server-ip
    DEPLOY_PATH ?= /home/ubuntu/dogtori-frontend

    ship: build-local deploy restart-server

    build-local:
        npm run build:production
    deploy:
        # Standalone, Static, Public 폴더 rsync 전송 로직 (상세 생략)
    restart-server:
    ssh $(DEPLOY_SERVER) "pm2 restart ktb-front || pm2 start server.js --name ktb-front"
    ```
---
## **6. 참고 ADR**

- [ADR-001: Big Bang Deployment 전략](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Cloud/ADRs/ADR-001-Big-Bang)
