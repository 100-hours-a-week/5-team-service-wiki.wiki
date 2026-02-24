# Grafana 대시보드 가이드 — "뭘 봐야 하는가"

우리 모니터링 스택에 있는 대시보드별로 **어떤 상황에서 뭘 봐야 하는지** 정리.

---

## 1. Service Overview

> 첫 번째로 보는 대시보드. "지금 서비스가 살아있나?" 한눈에 확인.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| API / Chat / Nginx / MySQL Status | 각 서비스 up/down | 빨간색이면 서비스 다운 |
| Blackbox Probe | 외부에서 접근 가능한지 | 실패 시 네트워크/DNS 문제 |
| Total Request Rate | 전체 트래픽 | 갑자기 0이면 장애, 급증이면 트래픽 폭주 |
| Overall Error Rate | 전체 에러 비율 | 1% 이상이면 뭔가 잘못됨 |
| Avg Response Time | 평균 응답 속도 | 평소 대비 급증하면 슬로우 쿼리/리소스 부족 |

**언제 보나:** 장애 의심 시 가장 먼저. 여기서 이상 보이면 해당 서비스 상세 대시보드로 이동.

---

## 2. HTTP RED Metrics

> Rate(요청량) / Error(에러율) / Duration(응답시간) — 서비스 건강의 3대 지표.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Request Rate by Service | 서비스별 초당 요청 수 | 특정 서비스만 요청 급감 = 해당 서비스 장애 |
| Request Rate by Endpoint | 어떤 API가 많이 호출되나 | 특정 엔드포인트 비정상 폭주 = 봇 공격 or 프론트 버그 |
| Error Rate (%) | 전체 에러 비율 추이 | 급증 시점 = 배포, DB 문제 등 |
| Error Rate by Endpoint | 어떤 API에서 에러가 나나 | 특정 API만 에러 = 해당 코드/쿼리 문제 |
| Status Code Distribution | 200/4xx/5xx 분포 | 5xx 급증 = 서버 에러, 499 급증 = 타임아웃 |
| Response Time (p50/p95/p99) | 응답 속도 분포 | p50은 괜찮은데 p99만 높으면 = 특정 조건에서만 느림 |
| Slow Endpoints (p99 > 1s) | 1초 넘는 느린 API | **오늘 meetings가 여기 떴을 것** |

**언제 보나:** "사이트가 느려요" 신고 시. 에러율 올라갈 때. 배포 후 성능 확인.

---

## 3. Service Monitoring (Prod & DEV)

> 종합 관제 대시보드. 핵심 지표 + HikariCP + API별 성능을 한 곳에서.

### 핵심 지표 (stat 패널)
| 패널 | 의미 | 위험 기준 |
|------|------|-----------|
| 평균 응답시간 | API 전체 평균 | > 500ms이면 점검 필요 |
| CPU 사용률 | 서버 CPU | > 80% 지속이면 스케일업 고려 |
| Heap 사용률 | JVM 메모리 | > 85% 지속이면 OOM 위험 |
| 요청/초 (RPS) | 현재 트래픽 | 평소 대비 급변 확인 |
| 활성 Thread | 동시 처리 중인 요청 | Tomcat max thread에 근접하면 병목 |
| 에러율 (5xx %) | 서버 에러 비율 | > 0.5% 이면 원인 파악 필요 |

### P0 API Critical Monitor
| 패널 | 의미 |
|------|------|
| 모임 페이지 RPS | **오늘 문제된 meetings API의 요청량** |
| 모임 진입 에러율 | meetings 관련 에러 비율 — **오늘 여기서 에러율 급증 보였을 것** |
| OAuth 로그인 RPS | 로그인 요청량 |
| OAuth 로그인 에러율 | 로그인 에러 — **오늘 499로 인한 에러 보였을 것** |

### 데이터베이스 (HikariCP)
| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Connection Pool 상태 | active/idle/total 커넥션 수 | active가 max에 근접 = 풀 고갈 위험 |
| Connection 획득 시간 | DB 커넥션 얻는 데 걸리는 시간 | > 100ms이면 풀 부족 |
| Timeout 횟수 | 커넥션 못 얻어서 타임아웃 | 1건이라도 있으면 즉시 확인 |
| Connection 사용 시간 | 커넥션 하나를 얼마나 오래 잡고 있나 | 급증 = 슬로우 쿼리 (오늘 8~9초 쿼리 시 여기서 보였을 것) |
| DB 풀 사용률 (%) | 풀 사용 비율 | > 80%이면 pool size 증가 검토 |
| Connection Pending | 커넥션 대기 중인 요청 | > 0 지속이면 풀 고갈 |

**언제 보나:** 서비스 전체 상태 모니터링. "DB가 느린 것 같다" 할 때 HikariCP 섹션 확인.

---

## 4. JVM - API / JVM - Chat

> Java 애플리케이션 내부 상태. 배포 후 안정성 확인에 핵심.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Uptime | 마지막 재시작 이후 시간 | 갑자기 리셋 = OOM이나 crash로 재시작된 것 |
| Heap Usage % | JVM 힙 메모리 사용률 | 톱니 모양이 정상 (GC 사이클). 우상향이면 메모리 누수 |
| Heap Memory | Used/Committed/Max 상세 | Used가 Max에 계속 닿으면 OOM 임박 |
| Non-Heap Memory | 메타스페이스 등 | 지속 증가하면 클래스 로더 누수 |
| GC Pause Duration | GC로 멈추는 시간 | > 200ms 자주 발생 시 응답 지연 원인 |
| GC Rate | GC 발생 빈도 | 급증하면 메모리 부족으로 GC가 자주 돌고 있는 것 |
| JVM Thread States | RUNNABLE/WAITING/BLOCKED | BLOCKED 급증 = 락 경합, WAITING 급증 = 데드락 의심 |
| Tomcat Threads | 현재 사용 중 스레드 / 최대 | max에 근접 = 요청 처리 병목 |
| HikariCP Connections | active/idle/pending | active 급증 = 슬로우 쿼리로 커넥션 오래 잡고 있음 |
| Connection Acquire Time | 커넥션 획득 대기 시간 | 급증 = DB 커넥션 부족 |
| CPU Usage | 프로세스 CPU | 지속 고사용 = 무한루프 or 과부하 |

**언제 보나:** 배포 후 안정성 확인. "메모리 문제인 것 같다" 할 때. GC로 인한 응답 지연 의심 시.

---

## 5. MySQL Dashboard

> DB 내부 상태. 슬로우 쿼리, 커넥션, 버퍼풀 확인.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Query Rate by Type | SELECT/INSERT/UPDATE/DELETE 비율 | SELECT만 급증 = 불필요한 반복 조회 |
| Current QPS | 초당 쿼리 수 | 갑자기 0이면 DB 다운 |
| Read vs Write Ratio | 읽기/쓰기 비율 | 평소와 다른 패턴이면 비정상 부하 |
| Active Connection | 현재 활성 커넥션 | 급증 = 슬로우 쿼리가 커넥션 오래 잡고 있음 |
| Clients Connections | 클라이언트별 커넥션 | 특정 앱이 커넥션을 과도하게 사용하는지 |
| MySQL Client Thread Activity | 스레드 상태 | Running 급증 = 쿼리 처리 중 밀림 |
| **MySQL Handlers** | **행 읽기/쓰기 방식별 카운트** | **`Handler_read_rnd_next` 급증 = 풀 테이블 스캔 (오늘 이슈!)** |
| MySQL Transaction Handlers | 트랜잭션 커밋/롤백 | 롤백 급증 = 데드락이나 에러 |
| Top Command Counters | 실행된 명령 종류 | 비정상적 명령 패턴 |
| Buffer Pool Size of Total RAM | 버퍼풀이 전체 RAM의 몇 % | 70~80%가 이상적 |
| InnoDB Buffer Pool Size | 버퍼풀 절대 크기 | 데이터 크기 대비 너무 작으면 디스크 I/O 증가 |
| MySQL Internal Memory Overview | 메모리 사용 상세 | 급증 시 메모리 누수 의심 |
| MySQL Network Traffic | DB 네트워크 트래픽 | 급증 = 대량 데이터 전송 (큰 결과셋 반환 등) |

### MySQL Handlers 상세 (오늘 이슈와 직결)

| Handler 이름 | 의미 | 풀스캔 여부 |
|-------------|------|-------------|
| `Handler_read_first` | 인덱스의 첫 행 읽기 | 풀 인덱스 스캔의 시작 |
| `Handler_read_key` | 인덱스 키로 직접 조회 | 정상 (인덱스 잘 타는 것) |
| `Handler_read_next` | 인덱스 정방향(ASC) 스캔 | 값이 크면 인덱스 범위 스캔이 넓은 것 |
| `Handler_read_prev` | 인덱스 역방향(DESC) 스캔 | **ORDER BY id DESC 시 사용. 급증하면 역방향 범위 스캔이 넓은 것** |
| `Handler_read_rnd_next` | 테이블 순서로 다음 행 읽기 | **풀 테이블 스캔! 급증하면 인덱스 누락** |
| `Handler_write` | 행 쓰기 | INSERT 관련 |

**오늘 케이스:** EXPLAIN에 `Backward index scan`이 찍혔으므로 `Handler_read_prev`가 **89.7K/sec**로 급증 (인덱스 `idx_meeting_list`를 역방향으로 82만 행 스캔). `read_next`가 아닌 `read_prev`인 이유는 `ORDER BY id DESC` 때문.

**언제 보나:** 쿼리가 느릴 때. DB CPU 급증 시. "인덱스를 안 타는 것 같다" 의심될 때.

---

## 6. Nginx Observability

> 외부 → 서버 진입점의 성능과 에러.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Request Time p50/p95/p99 | 전체 요청의 응답시간 분포 | p99 급증 = 일부 요청이 매우 느림 |
| Upstream Response Time p50/p95/p99 | 백엔드 응답 시간 | Request Time과 차이 크면 nginx 자체 지연 |
| 경로별 p95 Request Time | API별 응답 시간 | **특정 API만 느린지 바로 확인 가능** |
| 5xx Error Rate | 서버 에러 비율 | > 0이면 백엔드 문제 |
| HTTP Status 분포 | 200/3xx/4xx/5xx/499 | **499 급증 = 클라이언트 타임아웃 (오늘 이슈!)** |
| Active Connections | nginx 동시 연결 수 | max_worker_connections에 근접하면 병목 |
| TCP 소켓 상태 분포 | TIME_WAIT, ESTABLISHED 등 | TIME_WAIT 급증 = 커넥션 재사용 안 됨 |
| Nginx Access/Error Log | 원본 로그 | 에러 상세 원인 파악 |

**언제 보나:** "사이트 접속이 안 돼요" 시. 499/502/504 에러 확인 시. 특정 API만 느린지 확인.

---

## 7. Nginx Worker Connections

> nginx 자체의 커넥션 처리 능력.

| 패널 | 뭘 알 수 있나 | 이상 징후 |
|------|---------------|-----------|
| Active Connections | 현재 처리 중인 커넥션 | Worker Connections Limit에 근접하면 위험 |
| Connections by State | reading/writing/waiting | writing 급증 = 백엔드 응답 대기 |
| Dropped Connections | 처리 못하고 버린 커넥션 | > 0이면 worker_connections 증가 필요 |
| Connection Utilization | 한계 대비 사용률 | > 80%이면 증설 검토 |

**언제 보나:** 트래픽 급증 시. nginx 자체가 병목인지 확인할 때.

---

## 8. EC2 Resource (dev / prod)

> 서버 하드웨어 리소스.

| 패널 | 뭘 알 수 있나 | 위험 기준 |
|------|---------------|-----------|
| CPU Busy | CPU 사용률 | > 80% 지속 |
| RAM Used | 메모리 사용률 | > 90% |
| Root FS Used | 디스크 사용률 | > 85% (로그/데이터 정리 필요) |
| Sys Load | 시스템 부하 | CPU 코어 수 초과 시 과부하 |
| Disk IOps | 디스크 I/O 횟수 | 급증 시 DB 풀스캔 or 로그 폭주 |
| Network Traffic | 네트워크 사용량 | 급증 시 대량 데이터 전송 |

**언제 보나:** 서비스 느릴 때 하드웨어 병목 확인. 디스크 풀 알림 시.

---

## 9. Logs

> 로그 검색. 에러 원인 추적의 마지막 단계.

| 패널 | 용도 |
|------|------|
| Log Volume by App | 어떤 서비스에서 로그가 많이 발생하는지 |
| Error Rate Trend | 에러 로그 발생 추이 |
| Error Logs | ERROR 레벨 로그만 필터링 |
| Full Log Stream | 전체 로그 검색 |
| Nginx Access/Error Log | nginx 로그 검색 |

**언제 보나:** 다른 대시보드에서 이상 발견 후 원인 파악 시.

---

## 10. DB 무중단 마이그레이션 관제

> DB 마이그레이션(복제) 진행 시만 사용.

| 패널 | 의미 |
|------|------|
| 복제 지연 시간 | 소스 → 복제본 지연 (초) |
| SQL/IO 복제 Thread 상태 | 복제 정상 동작 여부 |
| 복제 에러 코드 | 복제 에러 |

**언제 보나:** DB 마이그레이션 작업 시에만.

---

## 장애 대응 시 대시보드 확인 순서

```
1. Service Overview     → 어디가 죽었나?
2. HTTP RED Metrics     → 에러/지연이 어느 API에서?
3. Service Monitoring   → HikariCP, 핵심 지표 이상?
4. 해당 서비스 상세:
   ├─ JVM (API/Chat)   → 메모리/GC/스레드 문제?
   ├─ MySQL Dashboard   → DB 커넥션/핸들러/버퍼풀?
   └─ Nginx             → 커넥션/타임아웃?
5. EC2 Resource         → 하드웨어 병목?
6. Logs                 → 원인 로그 찾기
```

---

## Example (2/20) 이슈에서 볼 수 있었던 것

| 대시보드 | 패널 | 보였을 것 |
|---------|------|-----------|
| HTTP RED | Slow Endpoints (p99 > 1s) | `/api/meetings` 8~9초 |
| HTTP RED | Status Code Distribution | 499 급증 |
| Service Monitoring | 모임 진입 에러율 | 에러율 급증 |
| Service Monitoring | Connection 사용 시간 | 8~9초로 급증 |
| Service Monitoring | OAuth 로그인 에러율 | 499로 에러 카운트 |
| Nginx Observability | 경로별 p95 Request Time | `/api/meetings` 응답시간 스파이크 |
| Nginx Observability | HTTP Status 분포 | 499 비율 증가 |
| MySQL | MySQL Handlers | `Handler_read_prev` 89.7K/sec 급증 (ORDER BY id DESC로 82만 행 역방향 스캔) |
| MySQL | Active Connection | 느린 쿼리 동안 커넥션 점유 |
