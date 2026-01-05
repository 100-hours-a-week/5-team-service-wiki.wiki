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

---

## **1. 배포 전 체크리스트 (Pre-Deploy)**

- main 브랜치 최신 상태 확인
- 배포 시간 공유 (Slack 등)
- 현재 접속 사용자 없음 확인
- 서버 접속 권한 확보

---

## **2. 배포 절차 (Deploy Steps)**

1. 운영 서버 SSH 접속
2. 기존 프로세스 종료

```
ps aux | grep app
kill <pid>
```

3. 코드 업데이트

```
git pull origin main
```

4. 빌드

```
./gradlew build   # backend 예시
```

5. 서버 재기동
6. 로그 확인

```
tail -f logs/app.log
```

---

## **3. 배포 후 체크리스트 (Post-Deploy)**

- 서버 프로세스 정상 기동
- Health Check API 200 OK
- 주요 API 1~2개 호출 테스트
- 에러 로그 없음 확인

---

## **4. 롤백 절차 (Rollback)**

1. 이전 커밋 확인

```
git log --oneline
```

2. 이전 버전 체크아웃

```
git checkout <commit-hash>
```

3. 재빌드 & 재기동
4. Health Check 확인

---

## **5. 장애 대응 가이드**

- 서버 기동 실패:
    - 로그 확인 → 빌드 에러 여부 점검
- 포트 충돌:
    - 기존 프로세스 완전 종료 확인
- 원인 파악 불가 시:
    - 즉시 롤백

---

## **6. 참고 ADR**

- [ADR-001: Big Bang Deployment 전략](https://github.com/100-hours-a-week/5-team-service-wiki/wiki/Cloud/ADRs/ADR-001-Big-Bang)
