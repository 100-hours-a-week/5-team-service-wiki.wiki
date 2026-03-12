# Doktori 모니터링 시스템 아키텍처 — 기술 의사결정 및 현황 분석

> **문서 버전**: v1.0
> **작성일**: 2026-03-12
> **대상 독자**: 팀 내부 엔지니어, 포트폴리오/면접 자료 활용
> **범위**: 현재 모니터링 구성, 기술 선택 근거, 업계 비교, 고도화 로드맵

---

## 목차

1. [문서 목적](#1-문서-목적)
2. [우리 서비스 맥락 요약](#2-우리-서비스-맥락-요약)
3. [현재 모니터링 시스템 개요](#3-현재-모니터링-시스템-개요)
4. [구성 요소별 설명](#4-구성-요소별-설명)
5. [데이터 수집/저장/조회 흐름](#5-데이터-수집저장조회-흐름)
6. [현재 구조의 강점](#6-현재-구조의-강점)
7. [현재 구조의 문제점 및 리스크](#7-현재-구조의-문제점-및-리스크)
8. [외부 사례 조사 결과](#8-외부-사례-조사-결과)
9. [사례별 검증 요약](#9-사례별-검증-요약)
10. [업계 표준/주요 패턴 정리](#10-업계-표준주요-패턴-정리)
11. [우리 서비스에 도입할 만한 것](#11-우리-서비스에-도입할-만한-것)
12. [도입 비권장 또는 보류할 것](#12-도입-비권장-또는-보류할-것)
13. [고도화 방안](#13-고도화-방안)
14. [우선순위 기반 실행 계획](#14-우선순위-기반-실행-계획)
15. [ADR 형식 요약](#15-adr-형식-요약)
16. [참고 출처 목록](#16-참고-출처-목록)
17. [최종 결론](#17-최종-결론)

---

## 1. 문서 목적

이 문서는 Doktori 서비스의 모니터링 시스템 전반을 **구조적으로 정리**하기 위해 작성되었다. 단순한 도구 나열이 아니라 다음을 포함한다:

- **현재 구성의 의도**: 왜 이 도구를 선택했고, 무엇을 포기했는가
- **데이터 흐름**: 메트릭/로그가 어디서 생성되어 어디에 저장되고 어떻게 조회되는가
- **트레이드오프**: 각 선택의 장단점과 대안
- **업계 비교**: 빅테크/CNCF 생태계에서 우리 구성이 어디에 위치하는가
- **고도화 방향**: 팀 규모와 운영 부담을 고려한 현실적 개선 로드맵

---

## 2. 우리 서비스 맥락 요약

| 항목 | 현황 |
|------|------|
| **인프라** | AWS EC2 기반 (EKS 미사용) |
| **백엔드** | Spring Boot 3.x (Java 21) — API 서버(8080) + Chat 서버(8081) |
| **메트릭 라이브러리** | Micrometer + Prometheus Registry |
| **로깅** | SLF4J + Logback, 프로덕션에서 Logstash JSON 포맷 |
| **DB** | MySQL (HikariCP 커넥션 풀) |
| **메시지 큐** | RabbitMQ (알림 처리) |
| **캐시** | Redis |
| **리버스 프록시** | Nginx |
| **인증** | JWT + Kakao OAuth |
| **실시간 통신** | WebSocket (STOMP) |
| **팀 규모** | 소규모 (전담 SRE 없음) |
| **배포 방식** | Blue-Green (API/Chat 독립 배포), GitHub Actions + AWS SSM |
| **모니터링 서버** | 전용 EC2 인스턴스 (13.125.29.187) |

---

## 3. 현재 모니터링 시스템 개요

### 아키텍처 다이어그램 (현재 상태)

```mermaid
graph TB
    subgraph "Dev EC2"
        API_D[API Server :8080]
        CHAT_D[Chat Server :8081]
        MYSQL_D[MySQL]
        RABBIT_D[RabbitMQ]
        NGINX_D[Nginx]
        ALLOY_D[Grafana Alloy<br/>메트릭+로그 수집]
        CADVISOR_D[cAdvisor<br/>컨테이너 메트릭]
    end

    subgraph "Prod EC2 — App Server"
        API_P[API Server :8080]
        CHAT_P[Chat Server :8081]
        ALLOY_SP[Alloy config-spring<br/>Spring 메트릭+로그]
        CADVISOR_SP[cAdvisor]
    end

    subgraph "Prod EC2 — Front/AI"
        FRONT[Frontend]
        AI[AI Server]
        ALLOY_BP[Alloy config-basic<br/>호스트+컨테이너 메트릭]
        CADVISOR_BP[cAdvisor]
    end

    subgraph "Prod EC2 — Nginx"
        NGINX_P[Nginx]
        NGINX_EXP[nginx-exporter :9113]
        ALLOY_NP[Alloy config-nginx<br/>Nginx 메트릭+로그]
        CADVISOR_NP[cAdvisor]
    end

    subgraph "Monitoring Server (13.125.29.187)"
        PROM[Prometheus v3.5.1<br/>:9090]
        LOKI[Loki 3.6.5<br/>:3100]
        GRAFANA[Grafana 12.3.3<br/>:3000]
        BB[Blackbox Exporter<br/>HTTP 프로브]
        CADVISOR_M[cAdvisor<br/>모니터링 서버 자체]
    end

    subgraph "외부"
        DISCORD[Discord<br/>4개 채널<br/>Critical/High/Warning/Info]
        S3[(AWS S3<br/>Loki 로그 저장)]
        CW[CloudWatch<br/>AWS 비용 추적]
    end

    API_D -- "/actuator/prometheus" --> ALLOY_D
    CHAT_D -- "/actuator/prometheus" --> ALLOY_D
    MYSQL_D --> ALLOY_D
    RABBIT_D --> ALLOY_D
    NGINX_D --> ALLOY_D
    CADVISOR_D --> ALLOY_D
    ALLOY_D -- "remote_write (메트릭)" --> PROM
    ALLOY_D -- "push (로그)" --> LOKI

    API_P --> ALLOY_SP
    CHAT_P --> ALLOY_SP
    CADVISOR_SP --> ALLOY_SP
    ALLOY_SP -- "remote_write" --> PROM
    ALLOY_SP -- "push" --> LOKI

    ALLOY_BP -- "remote_write" --> PROM
    ALLOY_BP -- "push" --> LOKI
    CADVISOR_BP --> ALLOY_BP

    NGINX_EXP --> ALLOY_NP
    CADVISOR_NP --> ALLOY_NP
    ALLOY_NP -- "remote_write" --> PROM
    ALLOY_NP -- "push" --> LOKI

    PROM --> GRAFANA
    LOKI --> GRAFANA
    CW --> GRAFANA
    BB -- "probe" --> PROM

    GRAFANA -- "알림" --> DISCORD
    LOKI -- "S3 백엔드" --> S3
```

### 구성 요소 요약

| 계층 | 도구 | 버전 | 역할 |
|------|------|------|------|
| **수집 에이전트** | Grafana Alloy | v1.9.0 | 메트릭 스크래핑 + 로그 수집 (통합 에이전트) |
| **컨테이너 메트릭** | cAdvisor | v0.56.2 | Docker 컨테이너 CPU/메모리/네트워크 |
| **메트릭 저장소** | Prometheus | v3.5.1 | TSDB, PromQL 쿼리 엔진 |
| **로그 저장소** | Loki | 3.6.5 | 라벨 기반 로그 인덱싱, S3 백엔드 |
| **시각화** | Grafana | 12.3.3 | 대시보드 16개, Unified Alerting |
| **블랙박스 프로브** | Blackbox Exporter | - | HTTP 엔드포인트 생존 확인 |
| **Nginx 메트릭** | nginx-exporter | 1.4 | Nginx stub_status → Prometheus 메트릭 |
| **알림** | Grafana Unified Alerting | - | 16개 룰, Discord 4채널 라우팅 |
| **비용 추적** | CloudWatch | - | 2개 AWS 계정 EstimatedCharges |

---

## 4. 구성 요소별 설명

### 4.1 Grafana Alloy — 통합 수집 에이전트

**역할**: 각 EC2 인스턴스에서 메트릭 스크래핑과 로그 수집을 단일 바이너리로 수행한다.

**선택 이유**:
- Promtail(로그)과 Prometheus Agent(메트릭)를 하나로 통합하여 EC2당 에이전트 수를 줄임
- Grafana Labs가 Promtail의 후속으로 공식 권장 (Promtail LTS 2025년 2월, **EOL 2026년 3월 2일**)
- OpenTelemetry Collector 호환 — 향후 OTel 마이그레이션 경로 확보
- 프로그래밍 가능한 컴포넌트 기반 설정 언어 (Alloy Flow)

**현재 구성**:
- **Dev**: `config.alloy` — 호스트 메트릭, MySQL, Spring Boot(api+chat), RabbitMQ, Nginx, cAdvisor, Docker 로그 수집
- **Prod Spring**: `config-spring.alloy` — API(8080)/Chat(8081) Actuator 스크래핑, Docker JSON 로그 파싱
- **Prod Basic**: `config-basic.alloy` — Front/AI 서버용 (Actuator 없음), 호스트+cAdvisor만
- **Prod Nginx**: `config-nginx.alloy` — nginx-exporter(9113) 스크래핑 + Nginx 로그 수집

**트레이드오프**:
| 장점 | 단점 |
|------|------|
| 단일 에이전트로 메트릭+로그 통합 | Alloy Flow 설정 언어 학습 곡선 |
| OTel 호환으로 미래 확장 가능 | Prometheus native scraping 대비 간접 레이어 추가 |
| 리소스 제한 가능 (256MB/0.25 CPU) | 에이전트 자체가 SPOF (에이전트 다운 시 데이터 유실) |

**대안 검토**:

| 대안 | 미채택 이유 |
|------|-------------|
| Promtail + Prometheus Agent | 두 프로세스 관리 필요, Promtail EOL 임박 |
| OpenTelemetry Collector | 벤더 중립적이나 Grafana 스택 통합이 Alloy보다 복잡 |
| Fluent Bit | 로그 전용, 메트릭 수집 별도 구성 필요 |
| Vector | 높은 성능이나 Grafana 생태계 통합 부족 |

**지금도 최선인가**: **예**. Promtail EOL을 앞두고 Alloy 전환은 적절한 선택이다. OTel Collector로의 전환은 벤더 중립성이 필요해질 때 고려하면 된다.

---

### 4.2 Prometheus — 메트릭 저장소 및 쿼리 엔진

**역할**: 시계열 데이터베이스(TSDB)로서 모든 메트릭을 저장하고, PromQL로 쿼리를 처리한다.

**선택 이유**:
- **업계 사실상 표준**: CNCF 졸업 프로젝트, 71% 조직이 사용 (Grafana 2025 서베이)
- SoundCloud가 마이크로서비스 모니터링을 위해 설계한 것이 기원 — 우리 유스케이스와 정확히 일치
- 다차원 라벨 모델이 서비스/환경/인스턴스별 슬라이싱에 적합
- Spring Boot Micrometer가 네이티브 Prometheus 레지스트리 지원
- Pull 모델 — 서비스 디스커버리 단순화, 에이전트-서버 간 결합도 낮음

**현재 구성**:
- 글로벌 스크래핑 간격: 15초
- remote_write receiver 활성화 (Alloy가 push)
- Pull 기반 직접 스크래핑: prometheus 자체, cAdvisor, blackbox-exporter
- Blackbox relabel: `dev.doktori.kr`, `doktori.kr` HTTP 프로브

**트레이드오프**:

| 장점 | 단점 |
|------|------|
| PromQL은 업계 표준 쿼리 언어 | 싱글 노드 — HA 없음 |
| 풍부한 생태계 (exporter, 대시보드) | 장기 보존에 부적합 (로컬 디스크 의존) |
| 낮은 운영 복잡도 (단일 바이너리) | 메트릭 cardinality 폭증 시 OOM 위험 |
| Grafana 네이티브 통합 | 수평 확장 불가 (Thanos/Mimir 필요) |

**대안 검토**:

| 대안 | 특징 | 미채택 이유 |
|------|------|-------------|
| **VictoriaMetrics** | Prometheus 대비 10x 압축, 50% 메모리 절감, 단일 노드 100만 samples/sec | 현재 규모에서 Prometheus로 충분. 스케일 이슈 발생 시 최우선 전환 후보 |
| **Thanos** | Prometheus에 사이드카 추가, S3 장기 저장 | HA/장기 보존 필요 시 고려. 현재 구조 대비 복잡도 증가 |
| **Grafana Mimir** | 멀티테넌트 엔터프라이즈급 | 최소 8 vCPU/16GB RAM — 오버스펙 |
| **AWS Managed Prometheus** | 운영 부담 제로 | 수집 비용 예측 어려움, 현재 자체 호스팅이 저렴 |
| **Datadog** | 통합 SaaS | $15/호스트/월 + 커스텀 메트릭 과금, 벤더 종속 |

**지금도 최선인가**: **예**. 소규모 팀, EC2 기반, Spring Boot 서비스에 Prometheus 단일 노드는 최적의 선택이다. Spotify가 자체 구축한 Heroic을 버리고 VictoriaMetrics로 전환한 사례가 보여주듯, **표준 도구를 쓰는 것이 장기적으로 유리하다.** 스케일 이슈가 생기면 VictoriaMetrics로 드롭인 교체가 가장 현실적이다.

---

### 4.3 Loki — 로그 저장소

**역할**: 라벨 기반 인덱싱으로 로그를 저장하고, LogQL로 조회한다. Grafana와 네이티브 통합.

**선택 이유**:
- **Elasticsearch 대비 10~100배 저렴한 스토리지** (S3 오브젝트 스토리지 사용)
- 라벨만 인덱싱 → CPU/RAM 사용량이 ELK 스택 대비 극적으로 낮음
- Grafana 네이티브 통합 — 대시보드에서 메트릭 ↔ 로그 상호 연결
- 모놀리식 모드로 단일 바이너리 실행 가능 — 운영 단순

**현재 구성**:
- TSDB 스토어 (v13 스키마)
- 듀얼 저장소: 파일시스템(2026-02-17~) → S3(2026-02-26~)
- 보존 기간: 30일
- Pattern Ingester 활성화
- 컴팩션: 10분마다

**트레이드오프**:

| 장점 | 단점 |
|------|------|
| S3 백엔드로 스토리지 비용 절감 | 임의 전문 검색(full-text search) 느림 |
| 라벨 인덱싱만으로 저리소스 운영 | 라벨 구조 설계가 쿼리 성능에 직접 영향 |
| Grafana 통합으로 메트릭-로그 상관 분석 | 대규모 비정형 텍스트 분석에는 부적합 |

**대안 검토**:

| 대안 | 미채택 이유 |
|------|-------------|
| **Elasticsearch/OpenSearch** | 풀텍스트 인덱싱으로 리소스 3~10배 소모, 3개 컴포넌트(ES+Logstash+Kibana) 운영 부담 |
| **CloudWatch Logs** | AWS 네이티브이나 쿼리 기능 제한적, Grafana 통합 제한 |
| **Splunk** | 엔터프라이즈급 비용, 소규모 팀에 부적합 |

**지금도 최선인가**: **예**. EC2 환경에서 로그 저장소로 Loki는 비용 효율성과 운영 단순성 면에서 최적이다. S3 백엔드 전환이 이미 완료되어 디스크 장애 시에도 로그 유실 위험이 낮다.

---

### 4.4 Grafana — 시각화 및 통합 알림

**역할**: 대시보드 시각화, 데이터소스 통합 쿼리, Unified Alerting을 통한 알림 관리.

**현재 구성**:
- **대시보드 16개**: Overview, HTTP RED, JVM(API/Chat), Logs, MySQL, RabbitMQ, Container Resources, Nginx(Connections/Observability), EC2 Resources(Dev/Prod), AWS Cost, DNS Cutover, DB Migration, Service Monitoring
- **데이터소스 4개**: Prometheus, Loki, CloudWatch (2개 계정)
- **알림 룰 16개**: 3개 그룹 (Infrastructure, Application, Info)
- **알림 라우팅**: severity 기반 4단계 (Critical/High/Warning/Info → Discord 4채널)

**대시보드별 핵심 지표**:

| 대시보드 | 주요 패널 | 데이터소스 |
|----------|----------|-----------|
| **Overview** | 서비스 상태(up/down), 전체 요청률, 에러율, 평균 응답시간 | Prometheus |
| **HTTP RED** | Rate by Service/Endpoint, Error Rate(%), p50/p95/p99, Slow Endpoints 테이블 | Prometheus |
| **JVM API/Chat** | Heap/Non-Heap, GC Pause, Thread States, Tomcat Threads, HikariCP Pool | Prometheus |
| **Logs** | Log Volume by App, Error/Warn Rate Trend, 서비스별 로그 스트림 | Loki |
| **MySQL** | Connection stats, Query metrics, InnoDB metrics | Prometheus |
| **RabbitMQ** | Message Throughput, Queue Depth, Failed Messages, Resource Usage | Prometheus |
| **Container Resources** | Memory Working Set, CPU Usage, Network I/O, CPU Throttling | Prometheus |
| **Nginx** | Active Connections, Request Rate, Connection Utilization | Prometheus |
| **AWS Cost** | 2개 계정 MTD 비용 (EstimatedCharges) | CloudWatch |

**알림 정책**:

| 심각도 | group_wait | group_interval | repeat_interval | Discord 채널 |
|--------|-----------|---------------|----------------|-------------|
| Critical | 10s | 1m | 15m | discord-critical |
| High | 30s | 5m | 1h | discord-high |
| Warning | 1m | 5m | 4h | discord-warning |
| Info | 5m | 15m | 12h | discord-info |

**알림 룰 목록** (16개):

| 그룹 | 룰 | 심각도 | for | 조건 |
|------|-----|--------|-----|------|
| Infrastructure | service_down | critical | 1m | `up == 0` |
| Infrastructure | probe_failure | critical | 5m | `probe_success == 0` |
| Infrastructure | disk_critical | critical | 5m | 디스크 사용률 > 90% |
| Infrastructure | high_cpu | high | 5m | CPU > 80% |
| Infrastructure | high_memory | high | 5m | 메모리 사용률 > 85% |
| Infrastructure | disk_warning | warning | 10m | 디스크 사용률 > 75% |
| Application | error_rate_critical | critical | 3m | 5xx 에러율 > 10% |
| Application | high_error_rate | high | 5m | 5xx 에러율 > 5% |
| Application | high_latency | high | 5m | p95 > 2000ms |
| Application | connection_pool_pressure | warning | 5m | HikariCP active > 80% |
| Application | rabbit_queue_depth | warning | 5m | 큐 메시지 > 1000 |
| Application | rabbit_unacked | warning | 5m | unacked 메시지 > 500 |
| Info | container_restart | info | 0m | 컨테이너 재시작 감지 |
| Info | high_gc_pause | info | 5m | GC pause > 500ms |
| Info | low_disk_space | info | 15m | 디스크 사용률 > 60% |
| Info | rabbit_consumer_down | info | 5m | consumer 수 == 0 |

**트레이드오프**:

| 장점 | 단점 |
|------|------|
| Unified Alerting으로 별도 Alertmanager 불필요 | 알림 룰이 Grafana에 종속 (Grafana 다운 시 알림 중단) |
| Provisioning YAML로 IaC 관리 | 대시보드 JSON이 거대해 수동 편집 어려움 |
| 멀티 데이터소스 통합 쿼리 | 대시보드 수 증가 시 actionable signal 희석 가능 |

---

### 4.5 Blackbox Exporter — 외부 프로브

**역할**: HTTP 엔드포인트에 주기적으로 요청을 보내 서비스 가용성을 사용자 관점에서 검증한다.

**현재 구성**: `dev.doktori.kr`, `doktori.kr` 대상 HTTP 프로브

**선택 이유**: 내부 메트릭이 정상이어도 사용자가 접근할 수 없는 상황(DNS, Nginx, 네트워크)을 감지. DoorDash의 Infra Prober와 동일한 개념으로, **능동 프로빙은 내부 메트릭만으로 놓치는 장애의 82.5% 탐지 시간을 단축**시켰다.

---

### 4.6 cAdvisor — 컨테이너 메트릭

**역할**: Docker 컨테이너별 CPU, 메모리(Working Set), 네트워크 I/O, CPU Throttling 메트릭 수집.

**현재 구성**: 리소스 제한 128MB/0.15 CPU, 모든 EC2 인스턴스에 배포

**선택 이유**: Docker 환경에서 컨테이너 레벨 리소스 사용량을 가장 정확하게 측정하는 도구. Kubernetes 없이도 독립 실행 가능.

---

### 4.7 nginx-exporter — Nginx 메트릭

**역할**: Nginx `stub_status` 모듈의 연결/요청 통계를 Prometheus 메트릭으로 변환.

**현재 구성**: Prod Nginx 서버에서 `localhost:8888/nginx_status` → exporter → Alloy 경로

---

### 4.8 Spring Boot Actuator + Micrometer — 애플리케이션 메트릭

**역할**: JVM, HTTP 요청, 커넥션 풀, 스레드 등 애플리케이션 레벨 메트릭을 `/actuator/prometheus` 엔드포인트로 노출.

**현재 구성**:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: prometheus, health, info
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true  # SLO 계산용 히스토그램
```

**노출 메트릭**:
- `http_server_requests_seconds` (method, uri, status, outcome 태그)
- `jvm_memory_used_bytes`, `jvm_gc_pause_seconds`
- `tomcat_threads_current_threads`, `tomcat_threads_busy_threads`
- `hikaricp_connections_active`, `hikaricp_connections_idle`
- `process_cpu_usage`, `system_cpu_usage`

---

### 4.9 구조화 로깅 + traceId — 로그 상관 분석

**역할**: 모든 로그에 JSON 구조와 `traceId`를 포함시켜 요청 단위 추적을 가능하게 한다.

**현재 구성**:
- **프로덕션 로그 포맷**: `logstash` (Logback JSON 인코더)
- **MdcTraceFilter**: 모든 HTTP 요청에 16자 traceId 부여 (또는 `X-Trace-Id` 헤더에서 수신)
- **StompChannelInterceptor**: WebSocket STOMP 메시지에도 traceId 부여
- **필터 등록**: `Ordered.HIGHEST_PRECEDENCE`로 가장 먼저 실행

**한계**:
- 현재 traceId는 **단일 서비스 내에서만 유효** (API→Chat 간 전파 없음)
- 분산 트레이싱(Tempo/Jaeger)과 통합되지 않은 **자체 구현**
- OpenTelemetry trace context 표준(`traceparent` 헤더)과 호환되지 않음

---

## 5. 데이터 수집/저장/조회 흐름

### 5.1 메트릭 흐름

```
Spring Boot /actuator/prometheus
       │
       ▼
Grafana Alloy (스크래핑 15s 간격)
       │
       ├── 라벨 추가: env, app, instance
       │
       ▼
Prometheus remote_write API (:9090)
       │
       ▼
Prometheus TSDB (로컬 디스크)
       │
       ▼
Grafana PromQL 쿼리 → 대시보드/알림
```

**추가 메트릭 경로**:
- cAdvisor → Alloy → Prometheus (컨테이너 메트릭)
- nginx-exporter → Alloy → Prometheus (Nginx 메트릭)
- MySQL exporter → Alloy → Prometheus (DB 메트릭)
- RabbitMQ management API → Alloy → Prometheus (큐 메트릭)
- Blackbox Exporter → Prometheus 직접 스크래핑 (HTTP 프로브)

### 5.2 로그 흐름

```
Docker Container stdout/stderr
       │
       ▼
Docker JSON log driver (10m max-size, 3 파일 로테이션)
       │
       ▼
Grafana Alloy (loki.source.docker → loki.process)
       │
       ├── JSON 파싱 (structured logs)
       ├── 라벨 추출: app, env, detected_level
       │
       ▼
Loki HTTP API (:3100)
       │
       ├── 2026-02-17~02-25: 파일시스템 저장
       ├── 2026-02-26~: S3 오브젝트 스토리지
       │
       ▼
Grafana LogQL 쿼리 → Logs 대시보드/알림
```

### 5.3 알림 흐름

```
Grafana Unified Alerting Engine
       │
       ├── PromQL 룰 평가 (메트릭 기반)
       │
       ▼
상태 변경 감지 (Normal → Pending → Firing)
       │
       ▼
Notification Policy (severity 기반 라우팅)
       │
       ├── Critical → discord-critical (10s wait, 15m repeat)
       ├── High → discord-high (30s wait, 1h repeat)
       ├── Warning → discord-warning (1m wait, 4h repeat)
       └── Info → discord-info (5m wait, 12h repeat)
       │
       ▼
Discord Webhook (커스텀 템플릿: 이모지 + 대시보드/로그/런북 링크)
```

### 5.4 저장 구조

| 데이터 | 저장소 | 보존 기간 | 백업 |
|--------|--------|----------|------|
| 메트릭 | Prometheus 로컬 디스크 | 기본 15일 (확인 필요) | ❌ 없음 |
| 로그 | Loki → S3 | 30일 | ✅ S3 내구성 |
| 대시보드/알림 | Grafana Provisioning YAML (Git) + Grafana SQLite | - | ✅ Git 관리 |
| 컨테이너 로그 원본 | Docker JSON log | 10m × 3 파일 | ❌ 로테이션 후 삭제 |

---

## 6. 현재 구조의 강점

### 6.1 올바른 기술 선택

- **Prometheus + Grafana + Loki**는 CNCF 졸업/인큐베이팅 프로젝트로 구성된 **업계 표준 스택**이다. Grafana 2025 서베이에서 71%의 조직이 이 조합을 사용한다.
- Cloudflare가 인프라 성장에도 Prometheus 기본 아키텍처를 거의 변경하지 않고 성공적으로 운영한 사례가 입증하듯, **단순한 Prometheus 구성은 놀라울 정도로 멀리 갈 수 있다.**

### 6.2 Infrastructure as Code

- 대시보드 16개와 알림 룰 16개가 모두 **Git으로 관리되는 Provisioning YAML/JSON**으로 정의되어 있다.
- Airbnb가 "Observability as Code"를 10년 넘게 실천하며 30만 개 알림을 관리하는 것과 같은 접근이다.
- 인스턴스 장애 시 재배포만으로 전체 모니터링 스택을 복원할 수 있다.

### 6.3 통합 에이전트 (Alloy)

- Promtail EOL(2026-03-02)을 앞두고 Alloy로 전환한 것은 **타이밍이 적절**하다.
- EC2 인스턴스당 하나의 에이전트로 메트릭+로그를 수집하여 운영 복잡도를 낮췄다.
- 리소스 제한(256MB/0.25 CPU)으로 애플리케이션에 미치는 영향을 최소화했다.

### 6.4 구조화 로깅 + traceId

- JSON 구조화 로깅과 traceId 부여는 **Pinterest가 iOS 장애 이후 도입한 것과 같은 "shift-left" 접근**이다.
- WebSocket(STOMP)까지 traceId를 부여한 것은 실시간 채팅 서비스 디버깅에 중요하다.

### 6.5 다단계 알림 라우팅

- severity 기반 4단계 Discord 라우팅은 **알림 피로 방지**에 효과적이다.
- 각 심각도별 group_wait/repeat_interval 차등 설정은 Google SRE 모범 사례와 일치한다.
- 커스텀 Discord 템플릿에 대시보드/로그/런북 링크가 포함되어 **알림 → 조사까지의 경로가 명확**하다.

### 6.6 S3 백엔드 전환

- Loki의 S3 백엔드 전환으로 로그 데이터 내구성이 **파일시스템 단일 디스크 → AWS S3 11 nines**로 향상되었다.

### 6.7 Blackbox 프로빙

- 내부 메트릭이 아닌 **사용자 관점의 가용성 확인**을 수행한다.
- DoorDash의 Infra Prober가 장애 탐지 시간을 82.5% 단축한 것과 같은 원리이다.

---

## 7. 현재 구조의 문제점 및 리스크

### 7.1 단일 실패점 (SPOF)

**[심각도: High]**

모니터링 서버(13.125.29.187)가 단일 EC2 인스턴스다. 이 서버가 다운되면:
- 메트릭 수집 중단 (Prometheus)
- 로그 수집 중단 (Loki — 단, S3에 이미 저장된 로그는 보존)
- 대시보드/알림 전체 중단 (Grafana)
- 블랙박스 프로브 중단

> **Meta의 접근**: 모니터링 인프라 자체의 복원력을 "Building Resilient Monitoring"이라는 별도 프로젝트로 관리한다. 모니터링이 관측 대상보다 먼저 죽으면 안 된다.

**완화 전략** (현실적):
- 모니터링 서버의 EBS 스냅샷 자동화
- Alloy에 WAL(Write-Ahead Log) 활성화 → 모니터링 서버 일시 중단 시 로컬 버퍼링
- CloudWatch 기본 EC2 메트릭을 백업 알림으로 활용

### 7.2 분산 트레이싱 부재

**[심각도: High]**

현재 traceId는 **서비스 내부**에서만 유효하다. API→Chat, API→AI 간 요청 추적이 불가능하다.

- 사용자 요청이 API 서버에서 시작 → Chat 서버 → RabbitMQ → 알림 처리를 거칠 때, 전체 경로를 단일 trace로 볼 수 없다.
- `X-Trace-Id` 헤더를 수동으로 전파해야 하며, OpenTelemetry `traceparent` 표준과 호환되지 않는다.

> **Uber, Slack, Shopify** 모두 분산 트레이싱을 "root cause 분석의 핵심"으로 꼽는다.

### 7.3 Prometheus 데이터 보존 위험

**[심각도: Medium]**

Prometheus가 로컬 디스크에만 저장한다. 디스크 장애 시 **모든 메트릭 히스토리가 유실**된다.
- Loki는 S3로 보호되지만, Prometheus는 아님
- SLO 달성률 계산(7일/30일 롤링)에 히스토리가 필수적

### 7.4 Alloy WAL 미활성화

**[심각도: Medium]**

현재 Alloy에 WAL이 비활성화되어 있다. 모니터링 서버 네트워크 단절 시 **수집된 메트릭/로그가 즉시 유실**된다.
- `log-reliability.md` 런북에서도 이 문제를 식별하고 WAL 활성화를 권장하고 있다.

### 7.5 메트릭 Cardinality 관리 부재

**[심각도: Medium]**

Spring Boot의 `http.server.requests` 메트릭은 `uri` 태그를 자동 포함한다.
- 경로 파라미터(`/api/users/123`)가 각각 고유한 시계열을 생성할 수 있다.
- Spotify가 Heroic에서 2주마다 2~3회 cardinality 폭증을 경험했던 것과 같은 문제.
- Prometheus OOM의 주요 원인이 cardinality 폭증이다.

**확인 필요**: Spring MVC의 URI 정규화(`/api/users/{id}`)가 적용되고 있는지 확인 필요.

### 7.6 알림 품질 — 정적 임계값 중심

**[심각도: Medium]**

현재 알림은 모두 **정적 임계값 기반**이다 (예: CPU > 80%, 에러율 > 10%). SLI/SLO 정의서 v2에서 정의한 **에러 버짓 소진율(burn rate) 기반 알림**은 아직 구현되지 않았다.

- 업계 연구에 따르면 정적 임계값 알림의 **85%가 거짓 양성**(false positive)이다.
- Google SRE Workbook은 **Multi-Window Burn Rate** 알림을 권장한다.

### 7.7 대시보드 과잉 가능성

**[심각도: Low]**

16개 대시보드가 존재한다. Honeycomb의 철학 — "대시보드는 '알고 있는 문제'만 보여준다. '모르는 문제'는 대시보드에 없다" — 을 감안하면:
- 대시보드를 많이 만들되 정작 장애 시 어떤 대시보드를 먼저 봐야 하는지 명확하지 않을 수 있다.
- `dns-cutover.json`, `db-migration.json` 같은 일회성 대시보드가 평상시 노이즈가 될 수 있다.

### 7.8 모니터링 서버 자체 모니터링

**[심각도: Low]**

Cloudflare의 "Monitoring Our Monitoring" 접근이 부재하다.
- Prometheus 스크래핑 실패, Loki 수집 지연, Grafana 프로세스 죽음을 감지하는 외부 체크가 없다.
- 모니터링이 죽으면 아무도 모른다.

---

## 8. 외부 사례 조사 결과

### 사례 1: Cloudflare — "단순한 Prometheus가 멀리 간다"

Cloudflare는 인프라 규모가 크게 성장했음에도 Prometheus 기본 아키텍처를 거의 변경하지 않고 운영에 성공했다. **Pint** 도구를 자체 개발하여 알림 룰의 유효성을 자동 검증하고, "graceful degradation" 철학으로 개발자가 Prometheus 전문가가 아니어도 메트릭을 배포할 수 있게 했다.

**우리에게 주는 시사점**: 현재 Prometheus 단일 노드 구성을 서두르러 바꿀 필요 없다. 대신 알림 룰 검증과 메타 모니터링에 투자하라.

### 사례 2: Spotify — Heroic 포기 → VictoriaMetrics 전환

자체 구축한 Heroic TSDB가 "유지보수가 어렵고, 비효율적"이 되어 VictoriaMetrics로 전환했다. 결과적으로 cardinality 폭증 사고가 2주에 2~3회에서 **0회**로 감소했다.

**우리에게 주는 시사점**: 커스텀 도구를 만들지 마라. 표준 도구를 쓰라. Prometheus에서 스케일 이슈가 생기면 VictoriaMetrics가 최우선 전환 후보다.

### 사례 3: DoorDash — 능동 프로빙으로 탐지 시간 82.5% 단축

Google의 Cloudprober를 기반으로 Infra Prober를 구축하여, 내부 메트릭만으로는 놓치는 인프라 장애를 능동적으로 감지했다. 14,000개 SLO를 자동화했다.

**우리에게 주는 시사점**: Blackbox Exporter로 이미 구현 중. 프로브 대상을 주요 사용자 여정별(로그인, 책 검색, 채팅 입장 등)로 확대하면 효과가 커진다.

### 사례 4: Airbnb — Alert Noise 90% 감소

알림 개발 프로세스를 개선하여 회사 전체 알림 노이즈를 90% 줄였다. 핵심은 "문화 문제가 아니라 도구/프로세스 문제"였다.

**우리에게 주는 시사점**: 알림 룰을 추가하기 전에 **"이 알림이 발동되면 어떤 행동을 취하는가?"**를 반드시 정의하라. 런북 연동이 핵심.

### 사례 5: Netflix — Atlas Streaming + Telltale 통합 신호

여러 신호(메트릭, 로그, 배포 이벤트, 업스트림 상태)를 하나의 건강도 뷰(Telltale)로 통합한다. Atlas Streaming Eval로 실시간 알림 평가를 수행한다.

**우리에게 주는 시사점**: Grafana에서 배포 어노테이션을 에러율 그래프 위에 오버레이하면 비슷한 효과를 얻을 수 있다. deploy-alert-suppression 런북의 "deployment metric condition" 개념과 일치.

### 사례 6: Shopify — OTel 전환으로 성능 15~20% 회복

독점 에이전트가 고처리량 서비스에서 15~20% 성능 오버헤드를 발생시켜 OpenTelemetry로 전환했다. 블랙프라이데이 2024에 1730억 요청을 처리하며 관측성 인프라 자체의 용량 계획이 필요했다.

**우리에게 주는 시사점**: Alloy의 리소스 제한(256MB/0.25 CPU)은 올바른 접근. 에이전트가 애플리케이션 성능에 미치는 영향을 주기적으로 확인하라.

### 사례 7: SoundCloud — Prometheus 탄생

StatsD + Graphite가 마이크로서비스 아키텍처에서 한계를 보여 Prometheus를 만들었다. Google의 Borgmon에서 영감을 받은 다차원 라벨 모델과 pull 기반 수집이 핵심 설계.

**우리에게 주는 시사점**: Prometheus는 **정확히 우리 유스케이스(마이크로서비스 모니터링)를 위해 만들어졌다.** 올바른 선택이다.

### 사례 8: Google SRE — Golden Signals + Burn Rate

4가지 황금 신호(Latency, Traffic, Errors, Saturation)와 에러 버짓 소진율 기반 알림이 현대 SRE의 기초다.

**우리에게 주는 시사점**: SLI/SLO 정의서 v2에 정의된 SLO를 실제 Prometheus 룰로 구현하라. Multi-Window Burn Rate 알림이 정적 임계값보다 효과적이다.

---

## 9. 사례별 검증 요약

| # | 출처 | 발행 주체 | 발행 시점 | 신뢰도 | 현재 유효성 | 적용 가능성 |
|---|------|----------|----------|--------|------------|------------|
| 1 | How Cloudflare Runs Prometheus at Scale | Cloudflare 엔지니어링 블로그 | 2024 | ★★★★★ | 유효 | 직접 적용 가능 |
| 2 | Spotify + VictoriaMetrics | VictoriaMetrics 블로그 | 2024-2025 | ★★★★☆ | 유효 | 스케일 이슈 발생 시 참고 |
| 3 | DoorDash Infra Prober | DoorDash 엔지니어링 블로그 | 2024 | ★★★★★ | 유효 | 일부 참고 가능 |
| 4 | Airbnb Alert Development | Airbnb 엔지니어링 (Medium) | 2026-03 | ★★★★★ | 유효 | 직접 적용 가능 |
| 5 | Netflix Telltale + Atlas Streaming | Netflix TechBlog | 2020-2023 | ★★★★★ | 유효 | 일부만 참고 가능 |
| 6 | Shopify OTel Migration | Shopify 엔지니어링/컨퍼런스 | 2024-2025 | ★★★★☆ | 유효 | 맥락상 참고 |
| 7 | SoundCloud Prometheus Origin | SoundCloud Dev Blog | 2016 | ★★★★★ | 역사적 맥락 | 맥락상 참고 |
| 8 | Google SRE Book/Workbook | Google | 2016/2018 | ★★★★★ | 유효 | 직접 적용 가능 |
| 9 | Grafana Observability Survey 2025 | Grafana Labs | 2025 | ★★★★★ | 유효 | 직접 적용 가능 |
| 10 | CNCF Observability Trends | CNCF | 2025 | ★★★★★ | 유효 | 직접 적용 가능 |
| 11 | OpenTelemetry Adoption Report | Grafana Labs | 2025 | ★★★★☆ | 유효 | 직접 적용 가능 |
| 12 | Uber Jaeger + M3 | Uber 엔지니어링 블로그 | 2017-2024 | ★★★★★ | 유효 (Jaeger v2) | 맥락상 참고 |
| 13 | Meta Scuba/ODS/Gorilla | Meta Research / @Scale | 2015-2023 | ★★★★★ | 아키텍처 원리 유효 | 맥락상 제한적 참고 |
| 14 | LinkedIn ThirdEye | LinkedIn 엔지니어링 블로그 | 2019 | ★★★★☆ | 원리 유효 | 일부만 참고 가능 |
| 15 | GitLab Prometheus Bundling | GitLab 공식 문서 | 최신 | ★★★★★ | 유효 | 일부 참고 가능 |
| 16 | Grafana LGTM Stack Architecture | Grafana Labs 공식 | 최신 | ★★★★★ | 유효 | 직접 적용 가능 |
| 17 | Pinterest Logging Overhaul | Pinterest 엔지니어링 | 2025-2026 | ★★★★☆ | 유효 | 일부 참고 가능 |

---

## 10. 업계 표준/주요 패턴 정리

### 10.1 Three Pillars of Observability

업계에서 관측성은 **세 가지 신호**로 구성된다. 이들은 대체재가 아니라 **보완재**이다.

| 신호 | 역할 | 주요 도구 | 우리 현황 |
|------|------|----------|----------|
| **Metrics** | "무엇이 잘못되었는가?" (증상 감지) | Prometheus, VictoriaMetrics, Datadog | ✅ 구현됨 |
| **Logs** | "왜 잘못되었는가?" (상세 맥락) | Loki, Elasticsearch, Splunk | ✅ 구현됨 |
| **Traces** | "어디서 잘못되었는가?" (요청 경로 추적) | Tempo, Jaeger, Zipkin | ❌ 미구현 |

### 10.2 주요 방법론

| 방법론 | 적용 대상 | 지표 | 우리 적용 |
|--------|----------|------|----------|
| **RED** (Rate, Errors, Duration) | 요청 기반 서비스 | 요청률, 에러율, 응답시간 | ✅ HTTP RED 대시보드 |
| **USE** (Utilization, Saturation, Errors) | 인프라 리소스 | CPU, 메모리, 디스크 | ✅ EC2/Container 대시보드 |
| **Golden Signals** (Google SRE) | 전체 서비스 | Latency, Traffic, Errors, Saturation | 🔶 부분 (Saturation 불완전) |

### 10.3 업계 스택 비교

| 구성 | 대표 사용자 | 장점 | 단점 |
|------|------------|------|------|
| **Prometheus + Grafana + Loki + Tempo** | 대부분 중소규모 + CNCF 생태계 (71%) | 무료, 표준, 유연 | 운영 부담 (HA, 백업, 업그레이드) |
| **Datadog** | Airbnb, 중대규모 SaaS | 올인원, 운영 부담 제로 | $15/host/월 + 커스텀 메트릭 과금 |
| **VictoriaMetrics + Grafana** | Spotify, 비용 민감 조직 | Prometheus 호환 + 10x 압축 | 생태계가 Prometheus보다 작음 |
| **ELK Stack** | 로그 중심 분석 조직 | 풀텍스트 검색 | 3~10x 리소스, 복잡한 운영 |
| **AWS CloudWatch + X-Ray** | AWS 네이티브 | 관리형, IAM 통합 | 쿼리 기능 제한, 벤더 종속 |
| **Chronosphere** | DoorDash, 대규모 마이크로서비스 | Cardinality 관리, M3 기반 | 엔터프라이즈 가격 |

### 10.4 Self-hosted vs SaaS 관측성

| 관점 | Self-hosted | SaaS (Datadog, Grafana Cloud 등) |
|------|-----------|------|
| **초기 비용** | 낮음 (EC2 비용만) | 월 구독 |
| **운영 부담** | 높음 (업그레이드, HA, 백업) | 거의 없음 |
| **커스터마이징** | 무제한 | 벤더 제공 범위 내 |
| **벤더 종속** | 없음 | 높음 |
| **데이터 주권** | 완전 통제 | 벤더 인프라 |
| **총 비용 (소규모)** | ~$30/월 (t3.medium) | $50~200+/월 |

Grafana 2025 서베이에 따르면 57%가 자체 호스팅을 유지하지만, SaaS 전환이 YoY 42% 증가했다. **운영 부담이 주 4시간 이상이면** SaaS 전환을 검토할 시점이다.

---

## 11. 우리 서비스에 도입할 만한 것

### 11.1 분산 트레이싱 — Grafana Tempo

**무엇**: 요청이 API→Chat→RabbitMQ를 거치는 전체 경로를 단일 트레이스로 추적.

**왜**: 현재 traceId가 서비스 내부에서만 유효하여 서비스 간 원인 분석이 불가능.

**어떻게**:
1. Spring Boot에 `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp` 추가
2. Tempo를 모니터링 서버에 모놀리식 모드로 배포 (S3 백엔드)
3. Alloy에 OTel trace receiver 추가
4. Grafana에서 로그의 traceId → Tempo trace 연결

**트레이드오프**: Tempo는 인덱싱이 없어 traceID를 알아야 조회 가능. 구조화 로그에 traceId가 이미 포함되어 있으므로 Loki → Tempo 연결로 해결.

### 11.2 에러 버짓 소진율 (Burn Rate) 알림

**무엇**: SLO 정의서 v2에 정의된 SLO를 실제 Prometheus 룰로 구현하고, 정적 임계값 대신 burn rate 기반 알림으로 전환.

**왜**: 정적 임계값 알림의 85%가 거짓 양성. Burn rate 알림은 **"SLO를 위반할 속도로 에러가 발생하고 있는가?"**를 판단하여 노이즈를 줄인다.

**예시 (SLO-1: API 가용성 99.5%, 7일 롤링)**:
```promql
# 1시간 짧은 윈도우 burn rate (14.4x = 2% 소진/시간)
sum(rate(http_server_requests_seconds_count{app="api",status=~"5.."}[1h]))
/ sum(rate(http_server_requests_seconds_count{app="api"}[1h]))
> (1 - 0.995) * 14.4
```

### 11.3 Alloy WAL 활성화

**무엇**: Grafana Alloy의 Write-Ahead Log를 활성화하여 모니터링 서버 네트워크 단절 시 로컬 버퍼링.

**왜**: 현재 모니터링 서버 장애 시 수집 데이터가 즉시 유실됨.

**비용**: 디스크 공간 약간 + 구성 변경 1줄. **즉시 적용 가능.**

### 11.4 Prometheus 원격 저장소 (S3 백업)

**무엇**: Prometheus 메트릭 히스토리를 S3에도 저장하여 디스크 장애 시 유실 방지.

**옵션**:
- Thanos Sidecar → S3 (가장 성숙)
- VictoriaMetrics 전환 (장기 보존 내장)
- Prometheus remote_write → S3 호환 저장소

### 11.5 메타 모니터링 (모니터링의 모니터링)

**무엇**: 모니터링 서버 자체의 건강을 외부에서 확인.

**어떻게**:
- AWS CloudWatch Agent를 모니터링 서버에 설치 → CPU/메모리/디스크 기본 메트릭
- CloudWatch Alarm → SNS → Discord 웹훅 (Grafana를 거치지 않는 독립 경로)
- 또는: 간단한 cron + curl 헬스체크 → 실패 시 Discord 알림

---

## 12. 도입 비권장 또는 보류할 것

### 12.1 보류: Elasticsearch/ELK Stack

**보류 이유**: Loki로 충분한 상황에서 3~10배 리소스를 소모하는 ELK는 과잉. 풀텍스트 검색이 필수적인 보안 분석/컴플라이언스 요구가 없는 한 도입 불필요.

### 12.2 보류: eBPF 기반 관측 도구 (Cilium Hubble, Pixie)

**보류 이유**: eBPF 관측 도구는 대부분 **Kubernetes 환경을 전제**한다. EC2 + Docker 환경에서는 전통적인 Micrometer/Prometheus 계측이 더 적합. EKS 전환 시 재검토.

### 12.3 보류: Grafana Mimir

**보류 이유**: 최소 8 vCPU/16GB RAM 요구. 멀티테넌트가 필요 없는 단일 팀에는 오버스펙. Prometheus 단일 노드가 한계에 도달하면 VictoriaMetrics를 먼저 검토.

### 12.4 보류: Chronosphere / 상용 관측성 플랫폼

**보류 이유**: 엔터프라이즈 가격대. DoorDash처럼 수천 마이크로서비스를 운영하는 규모에서 비로소 가치가 있다.

### 12.5 비권장: 커스텀 TSDB / 모니터링 도구 자체 개발

**비권장 이유**: Spotify의 Heroic 사례가 보여주듯 자체 도구는 장기적으로 유지보수 부담이 된다. 표준 도구를 쓰라.

---

## 13. 고도화 방안

### 13.1 단기 (1~2주)

| # | 작업 | 효과 | 난이도 |
|---|------|------|--------|
| 1 | **Alloy WAL 활성화** | 네트워크 단절 시 데이터 유실 방지 | ★☆☆ |
| 2 | **메타 모니터링 설정** (CloudWatch Alarm으로 모니터링 서버 감시) | 모니터링 SPOF 완화 | ★★☆ |
| 3 | **Cardinality 감사** (URI 태그 정규화 확인, 총 시계열 수 확인) | Prometheus OOM 예방 | ★☆☆ |
| 4 | **대시보드 정리** (일회성 대시보드 폴더 분리, 장애 시 진입점 명확화) | Actionable signal 집중 | ★☆☆ |
| 5 | **Grafana Silence API를 배포 스크립트에 통합** | 배포 중 거짓 양성 알림 억제 | ★★☆ |

### 13.2 중기 (1~2개월)

| # | 작업 | 효과 | 난이도 |
|---|------|------|--------|
| 6 | **SLO 기반 Burn Rate 알림 구현** (SLO-1~4) | 알림 품질 향상, 거짓 양성 감소 | ★★★ |
| 7 | **Grafana Tempo 도입** (모놀리식 + S3) | 서비스 간 분산 트레이싱 | ★★★ |
| 8 | **OTel tracing 계측** (Spring Boot micrometer-tracing) | API→Chat→RabbitMQ 추적 | ★★★ |
| 9 | **Prometheus 장기 저장** (Thanos Sidecar 또는 VictoriaMetrics 평가) | 메트릭 히스토리 보호, SLO 30일 롤링 | ★★★ |
| 10 | **알림 월간 감사 프로세스 수립** (actionable 비율 80%+ 목표) | 알림 피로 방지 | ★★☆ |

### 13.3 장기 (3~6개월)

| # | 작업 | 효과 | 난이도 |
|---|------|------|--------|
| 11 | **OpenTelemetry 계측 전면 전환** (Micrometer → OTel SDK) | 벤더 중립, traces/metrics/logs 통합 | ★★★★ |
| 12 | **에러 버짓 정책 운영** (SLO 위반 시 feature freeze 등) | SRE 성숙도 향상 | ★★★ |
| 13 | **Blackbox 프로브 확대** (주요 사용자 여정별: 로그인, 검색, 채팅) | 사용자 관점 가용성 확인 강화 | ★★☆ |
| 14 | **Incident Response 자동화** (알림 → 인시던트 생성 → 런북 연결) | MTTR 단축 | ★★★ |
| 15 | **Capacity Planning 대시보드** (추세 기반 리소스 예측) | 사전 스케일링 | ★★★ |

---

## 14. 우선순위 기반 실행 계획

```
Phase 1: 안정화 (1~2주)
├── Alloy WAL 활성화
├── 메타 모니터링 (CloudWatch → Discord)
├── Cardinality 감사
└── Grafana Silence API 배포 통합

Phase 2: 알림 고도화 (2~4주)
├── SLO Burn Rate 알림 구현 (SLO-1~4)
├── 정적 임계값 알림 정리/통합
├── 알림 감사 프로세스 수립
└── 대시보드 정리 + 장애 진입점 명확화

Phase 3: 분산 트레이싱 (4~8주)
├── Grafana Tempo 모놀리식 배포
├── Spring Boot OTel tracing 계측
├── Loki → Tempo traceId 연결
└── API→Chat→RabbitMQ 트레이스 검증

Phase 4: 장기 저장 + SRE 성숙 (2~3개월)
├── Prometheus 장기 저장 (VictoriaMetrics 또는 Thanos)
├── 에러 버짓 정책 운영
├── Blackbox 프로브 사용자 여정 확대
└── Incident Response 워크플로우 자동화
```

---

## 15. ADR 형식 요약

### ADR-001: 모니터링 스택으로 Prometheus + Grafana + Loki 선택

**상태**: 승인, 운영 중

**맥락**: AWS EC2 기반 Spring Boot 마이크로서비스를 소규모 팀이 운영. 비용 효율적이고 운영 가능한 관측성 스택이 필요했다.

**결정**: CNCF 생태계의 Prometheus(메트릭), Loki(로그), Grafana(시각화/알림)를 자체 호스팅 모놀리식 구성으로 채택.

**근거**:
- 업계 71% 채택률의 사실상 표준
- PromQL/LogQL 쿼리 언어의 범용성
- Micrometer를 통한 Spring Boot 네이티브 통합
- 단일 EC2 인스턴스로 운영 가능한 낮은 리소스 요구
- Grafana Unified Alerting으로 별도 Alertmanager 불필요

**트레이드오프**:
- 자체 호스팅 운영 부담 (업그레이드, 백업, HA는 자체 책임)
- 모니터링 서버 SPOF (CloudWatch 백업 알림으로 완화)
- 분산 트레이싱은 별도 도입 필요 (Tempo 계획)

**대안 기각**:
- Datadog: 비용 ($15/host + 메트릭 과금), 벤더 종속
- AWS CloudWatch: 쿼리 기능 제한, Grafana 통합 부자연스러움
- ELK Stack: 3~10배 리소스, 운영 복잡도

---

### ADR-002: 수집 에이전트로 Grafana Alloy 채택

**상태**: 승인, 운영 중

**맥락**: EC2 인스턴스에서 메트릭과 로그를 수집해 모니터링 서버로 전송하는 에이전트가 필요했다. Promtail의 EOL(2026-03-02)이 임박했다.

**결정**: Grafana Alloy v1.9.0을 통합 에이전트로 채택. 메트릭(remote_write)과 로그(Loki push)를 단일 프로세스로 수집.

**근거**:
- Promtail 후속으로 Grafana Labs 공식 권장
- OTel Collector 호환 — 향후 확장 경로 확보
- EC2당 프로세스 수 최소화 (2개→1개)
- 프로그래밍 가능한 컴포넌트 기반 설정

**트레이드오프**:
- Alloy Flow 설정 언어 학습 필요
- 에이전트 자체 SPOF (WAL 활성화로 완화 예정)

---

### ADR-003: 로그 저장소를 Loki S3 백엔드로 전환

**상태**: 승인, 운영 중

**맥락**: 초기에는 파일시스템 저장을 사용했으나 디스크 장애 시 로그 유실 위험이 있었다.

**결정**: 2026-02-26부터 S3 오브젝트 스토리지 백엔드로 전환. TSDB v13 스키마 사용.

**근거**:
- AWS S3의 11 nines 내구성
- 로컬 디스크 용량 제한 해소
- 30일 보존 비용이 S3에서 극히 저렴

---

## 16. 참고 출처 목록

### 공식 문서

| # | 출처 | URL |
|---|------|-----|
| 1 | Prometheus 공식 문서 | https://prometheus.io/docs/ |
| 2 | Grafana Labs — Alloy FAQ | https://grafana.com/blog/grafana-agent-to-grafana-alloy-opentelemetry-collector-faq/ |
| 3 | Grafana Loki Architecture | https://grafana.com/docs/loki/latest/get-started/architecture/ |
| 4 | OpenTelemetry 공식 문서 | https://opentelemetry.io/docs/ |
| 5 | Google SRE Book Ch.6 — Monitoring Distributed Systems | https://sre.google/sre-book/monitoring-distributed-systems/ |
| 6 | Google SRE Workbook — Alerting on SLOs | https://sre.google/workbook/alerting-on-slos/ |
| 7 | Micrometer Prometheus Documentation | https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html |
| 8 | AWS Managed Prometheus Pricing | https://aws.amazon.com/prometheus/pricing/ |
| 9 | Grafana LGTM Stack Guide | https://grafana.com/go/webinar/getting-started-with-grafana-lgtm-stack/ |
| 10 | CNCF OpenTelemetry Project Page | https://www.cncf.io/projects/opentelemetry/ |

### 엔지니어링 블로그 / 사례 연구

| # | 출처 | URL |
|---|------|-----|
| 11 | Cloudflare — How We Run Prometheus at Scale | https://blog.cloudflare.com/how-cloudflare-runs-prometheus-at-scale/ |
| 12 | Cloudflare — Monitoring Our Monitoring | https://blog.cloudflare.com/monitoring-our-monitoring/ |
| 13 | Netflix — Telltale Application Monitoring | https://netflixtechblog.com/telltale-netflix-application-monitoring-simplified-5c08bfa780ba |
| 14 | Netflix — Improved Alerting with Atlas Streaming Eval | https://netflixtechblog.com/improved-alerting-with-atlas-streaming-eval-e691c60dc61e |
| 15 | Airbnb — Upleveling Alert Development (2026-03) | https://medium.com/airbnb-engineering/it-wasnt-a-culture-problem-upleveling-alert-development-at-airbnb-01e2290eb0f5 |
| 16 | DoorDash — Infra Prober Active Monitoring | https://careersatdoordash.com/blog/infra-prober-active-infrastructure-monitor/ |
| 17 | Uber — Optimizing Observability (Jaeger, M3, XYS) | https://www.uber.com/blog/optimizing-observability/ |
| 18 | Spotify + VictoriaMetrics | https://victoriametrics.com/blog/spotifys-performance-and-control-across-large-monitoring-environments-with-victoriametrics/ |
| 19 | Spotify — Monitoring at Spotify: Introducing Heroic | https://engineering.atspotify.com/2015/11/monitoring-at-spotify-introducing-heroic |
| 20 | Shopify — Planet-Scale Observability | https://horovits.medium.com/shopifys-journey-to-planet-scale-observability-9c0b299a04dd |
| 21 | SoundCloud — Prometheus Origin | https://developers.soundcloud.com/blog/prometheus-monitoring-at-soundcloud/ |
| 22 | Pinterest — Autonomous Observability | https://medium.com/pinterest-engineering/autonomous-observability-at-pinterest-part-1-of-2-eb0adae830ba |
| 23 | LinkedIn — Smart Alerts in ThirdEye | https://engineering.linkedin.com/blog/2019/06/smart-alerts-in-thirdeye--linkedins-real-time-monitoring-platfor |

### 서베이 / 분석 자료

| # | 출처 | URL |
|---|------|-----|
| 24 | Grafana Observability Survey 2025 | https://grafana.com/observability-survey/2025/ |
| 25 | Grafana OpenTelemetry Report | https://grafana.com/opentelemetry-report/ |
| 26 | CNCF — Observability Trends in 2025 | https://www.cncf.io/blog/2025/03/05/observability-trends-in-2025-whats-driving-change/ |
| 27 | incident.io — Alert Fatigue Solutions 2025 | https://incident.io/blog/alert-fatigue-solutions-for-dev-ops-teams-in-2025-what-works |

### 도구 비교

| # | 출처 | URL |
|---|------|-----|
| 28 | Thanos vs VictoriaMetrics vs Mimir Benchmarks (2025) | https://onidel.com/blog/prometheus-storage-comparison-2025 |
| 29 | Grafana Tempo vs Jaeger — Last9 | https://last9.io/blog/grafana-tempo-vs-jaeger/ |
| 30 | Loki vs Elasticsearch — SigNoz | https://signoz.io/blog/loki-vs-elasticsearch/ |
| 31 | Datadog vs Grafana — Vantage | https://www.vantage.sh/blog/datadog-vs-grafana-cost |
| 32 | Prometheus vs VictoriaMetrics — Last9 | https://last9.io/blog/prometheus-vs-victoriametrics/ |

---

## 17. 최종 결론

### [현재 구성 평가]

- **유지할 것**:
  - Prometheus + Grafana + Loki 핵심 스택
  - Grafana Alloy 통합 에이전트
  - 구조화 로깅 (Logstash JSON + traceId)
  - severity 기반 4단계 Discord 알림 라우팅
  - 대시보드/알림 IaC (Provisioning YAML/JSON + Git)
  - Blackbox Exporter 외부 프로빙
  - Loki S3 백엔드

- **개선할 것**:
  - Alloy WAL 활성화 (데이터 유실 방지)
  - 정적 임계값 → SLO Burn Rate 알림 전환
  - traceId 서비스 간 전파 (자체 구현 → OTel 표준)
  - 메트릭 cardinality 관리 (URI 태그 정규화 감사)
  - Prometheus 메트릭 히스토리 백업 (S3 또는 VictoriaMetrics)
  - 모니터링 서버 자체 모니터링 (메타 모니터링)

- **재검토할 것**:
  - 대시보드 16개의 실제 활용도 (일회성 대시보드 정리)
  - Info 등급 알림 4개의 actionable 여부
  - 배포 시 알림 억제 전략 (Silence API 도입 시점)

### [핵심 리스크]

1. **모니터링 서버 SPOF**: 단일 EC2 다운 시 메트릭/로그/알림 전체 중단
2. **분산 트레이싱 부재**: API→Chat→RabbitMQ 경로에서 root cause 분석 불가
3. **Prometheus 데이터 무방비**: 로컬 디스크만 사용, 디스크 장애 시 모든 메트릭 히스토리 유실
4. **Alloy WAL 미활성화**: 네트워크 단절 시 즉각적 데이터 유실
5. **Cardinality 미관리**: URI 태그로 인한 시계열 폭증 → Prometheus OOM 가능성

### [추천 개선안]

- **1순위**: Alloy WAL 활성화 + 메타 모니터링 설정 (비용 거의 제로, 즉시 적용)
- **2순위**: SLO Burn Rate 알림 구현 (SLO 정의서 v2 기반, 알림 품질 대폭 향상)
- **3순위**: Grafana Tempo 도입 + OTel tracing 계측 (서비스 간 추적, MTTR 단축)

### [도입 후보]

| 도구/방식 | 기대 효과 | 트레이드오프 | 도입 시점 |
|----------|----------|-------------|----------|
| **Grafana Tempo** (모놀리식 + S3) | 서비스 간 분산 트레이싱, root cause 분석 | 추가 리소스, OTel 계측 작업 필요 | Phase 3 (4~8주) |
| **VictoriaMetrics** | Prometheus 대비 10x 압축, 50% 메모리 절감, 장기 보존 내장 | 마이그레이션 작업, Prometheus 생태계보다 작은 커뮤니티 | Phase 4 (Prometheus 스케일 이슈 발생 시) |
| **OTel SDK** (micrometer-tracing-bridge) | 벤더 중립 계측, traces/metrics/logs 통합 | 라이브러리 추가, 설정 복잡도 | Tempo 도입과 동시 |

### [보류 후보]

| 도구/방식 | 보류 이유 |
|----------|----------|
| **Elasticsearch/ELK** | Loki로 충분. 3~10배 리소스 낭비. 풀텍스트 검색 불필요. |
| **eBPF 관측 도구** (Hubble, Pixie) | Kubernetes 전제. EC2+Docker에서는 전통 계측이 적합. |
| **Grafana Mimir** | 최소 8vCPU/16GB. 멀티테넌트 불필요. VictoriaMetrics가 현실적. |
| **Chronosphere / 상용 SaaS** | 엔터프라이즈 가격대. 현재 규모에 부적합. |
| **커스텀 TSDB** | Spotify Heroic 실패 사례. 표준 도구를 써라. |

### [장기 방향]

- **Metrics**: Prometheus → (필요 시) VictoriaMetrics. OTel 수집 표준화.
- **Logs**: Loki S3 유지. 구조화 로깅 고도화 (더 풍부한 컨텍스트 필드).
- **Traces**: Grafana Tempo 도입 → OTel tracing 전면 계측.
- **Alerting**: 정적 임계값 → SLO Burn Rate 전환. 월간 알림 감사. actionable 비율 80%+ 목표.
- **SLI/SLO**: 정의서 v2의 SLO-1~4 실구현 → 에러 버짓 정책 운영 → 월간 SLO 리포트.
- **Incident Response 연계**: 알림 → 인시던트 자동 생성 → 런북 자동 연결 → MTTR 측정 및 추적.

---

> **최종 평가**: 현재 Doktori의 모니터링 시스템은 **팀 규모와 인프라 규모에 적합한 올바른 기술 선택** 위에 구축되어 있다. Prometheus + Grafana + Loki + Alloy 조합은 업계 71%가 채택한 사실상의 표준이며, IaC 관리와 4단계 알림 라우팅은 성숙한 운영 수준을 보여준다. 가장 시급한 개선은 (1) 데이터 유실 방지(WAL + 메타 모니터링), (2) 알림 품질 향상(Burn Rate), (3) 분산 트레이싱 도입(Tempo)이며, 이 세 가지만으로도 장애 탐지에서 root cause 분석까지의 시간을 크게 단축할 수 있다.