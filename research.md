# research.md

## 1) 프로젝트 한눈에 보기

이 저장소는 Docker Compose로 구동되는 멀티 컨테이너 Fibonacci 데모 앱이다.
사용자가 웹 UI에서 숫자 인덱스를 제출하면:

1. API가 Redis와 PostgreSQL에 작업/기록을 남기고,
2. Worker가 Redis pub/sub 이벤트를 받아 Fibonacci를 계산하고,
3. 결과를 Redis hash에 저장,
4. 프론트엔드가 API를 통해 조회해 화면에 표시한다.

핵심 목적은 **비동기 작업 분리(웹/API와 CPU 작업 분리)** + **Compose 기반 서비스 오케스트레이션 학습**이다.

---

## 2) 최상위 구조 분석

루트 파일/디렉토리:

- `docker-compose.yml`: 개발 스택 전체 오케스트레이션
- `CLAUDE.md`: 저장소 운영/실행/아키텍처 안내 문서
- `nginx/`: 외부 진입점 reverse proxy
- `client/`: React SPA
- `server/`: Express API + Postgres/Redis 연결
- `worker/`: Redis 구독 기반 Fibonacci 계산 워커
- `.claude/settings.local.json`: 로컬 에이전트 권한 허용 규칙

이 프로젝트는 단일 코드베이스(monorepo)에 4개 앱(`nginx`, `client`, `api`, `worker`)을 함께 둔 형태다.

---

## 3) CLAUDE.md 정독 결과

`CLAUDE.md`는 아래 내용을 명확히 정의한다.

- 프로젝트 목적: Docker 다중 컨테이너 Fibonacci 앱
- 실행 방법: `docker-compose up --build`, `-d`, `down`
- 접속 주소: `http://localhost:3050`
- 아키텍처: 브라우저 → nginx → client/api → Redis/Postgres → worker
- 데이터 흐름:
  - `POST /api/values` → Redis placeholder 저장 + publish + PG insert
  - worker 계산 후 Redis 업데이트
  - 프론트가 `GET /api/values/current`, `GET /api/values/all` 조회
- 인덱스 제한: 40 초과 시 422

코드와 대조 시 대부분 일치한다. 다만 문서의 “폴링” 표현과 달리 실제 `Fib.js`는 주기적 `setInterval` 폴링이 아니라 **마운트 시 1회 + 제출 직후 재조회** 방식이다.

---

## 4) 컨테이너/네트워크/라우팅 동작

### 4.1 docker-compose.yml

정의 서비스:

- `postgres` (`postgres:latest`), `POSTGRES_PASSWORD=postgres_password`
- `redis` (`redis:latest`)
- `nginx` (빌드: `nginx/Dockerfile.dev`, 포트 `3050:80`, `depends_on: api, client`)
- `api` (빌드: `server/Dockerfile.dev`, 소스 볼륨 마운트, DB/Redis 환경변수)
- `client` (빌드: `client/Dockerfile.dev`, 소스 볼륨 마운트, `WDS_SOCKET_PORT=0`)
- `worker` (빌드: `worker/Dockerfile.dev`, 소스 볼륨 마운트, Redis 환경변수)

개발 모드 특징:

- `api`, `client`, `worker` 모두 코드 디렉토리를 `/app`에 bind mount
- `/app/node_modules` 익명 볼륨으로 호스트 `node_modules` 충돌 회피
- nginx는 외부 진입 포인트로 고정

### 4.2 nginx reverse proxy

`nginx/default.conf`:

- `location /` → `http://client` (React dev server)
- `location /ws` → `http://client` + WebSocket 헤더 (CRA HMR 지원)
- `location /api` → `/api/(.*)`를 `/$1`로 rewrite 후 `http://api`

즉 브라우저는 항상 `localhost:3050`만 호출하고, nginx가 내부 서비스로 분기한다.

---

## 5) API 서버(server) 상세 분석

주요 파일:

- `server/index.js`
- `server/keys.js`
- `server/package.json`
- `server/Dockerfile.dev`, `server/Dockerfile`

### 5.1 실행/런타임

- 개발: `npm run dev` → `NODE_ENV=development nodemon`
- 배포: `npm run start` → `NODE_ENV=production node index.js`
- Docker는 node 16-alpine 기반

### 5.2 데이터 계층

PostgreSQL:

- `pg.Pool` 생성
- connect 이벤트에서 `CREATE TABLE IF NOT EXISTS values (number INT)` 실행
- `GET /values/all`은 `SELECT * from values`
- `POST /values`는 `INSERT INTO values(number) VALUES($1)`

Redis:

- `redis.createClient` with `retry_strategy: () => 1000`
- `redisPublisher = redisClient.duplicate()`
- `GET /values/current`은 `hgetall('values')`
- `POST /values`는 `hset('values', index, 'Nothing yet!')` 후 `publish('insert', index)`

### 5.3 API 엔드포인트

- `GET /` → `Hi`
- `GET /values/all` → PostgreSQL rows 반환
- `GET /values/current` → Redis hash 반환
- `POST /values`:
  - `index` 파싱
  - `index > 40`이면 HTTP 422 `Index too high`
  - Redis placeholder 저장
  - insert 이벤트 발행
  - PG insert
  - `{ working: true }` 응답

### 5.4 관찰 포인트

- `POST /values`에서 Redis/PG 작업 `await` 처리가 없어 실패 시 응답-실제 저장 간 불일치 가능성
- SQL 테이블에 PK/중복 제약 없음 (동일 인덱스 중복 기록 가능)
- 입력 검증이 `> 40`만 체크: 음수/비숫자 문자열은 별도 거부 로직 없음
- production에서만 `ssl: { rejectUnauthorized: false }` 설정

---

## 6) Worker(worker) 상세 분석

주요 파일:

- `worker/index.js`
- `worker/keys.js`
- `worker/package.json`
- `worker/Dockerfile.dev`, `worker/Dockerfile`

동작:

1. Redis client/subscriber 생성
2. `sub.subscribe('insert')`
3. 메시지 수신 시 `fib(parseInt(message))` 계산
4. `hset('values', message, result)` 저장

`fib` 구현은 순수 재귀(메모이제이션 없음):

- `index < 2`이면 1 반환
- 그 외 `fib(n-1)+fib(n-2)`

의도적으로 비효율적인 CPU 작업을 워커에 분리한 구조다. 따라서 API에서 `>40` 제한을 두고 계산 폭주를 제어한다.

주의점:

- 음수 입력 시 `fib(-1)`이 바로 1로 반환되어 수학적 정의와 다를 수 있음
- 비숫자 문자열 parse 결과가 `NaN`이면 재귀 종료 조건을 만족하지 않아 문제를 유발할 수 있음

---

## 7) Client(client) 상세 분석

주요 파일:

- `client/src/App.js`
- `client/src/Fib.js`
- `client/src/OtherPage.js`
- `client/src/App.test.js`
- Docker/Nginx 파일들

### 7.1 라우팅/화면

- `react-router-dom@4.3.1` 사용
- `/` → `Fib` 컴포넌트
- `/otherpage` → `OtherPage`
- 상단 헤더에 로고/링크

### 7.2 Fib 컴포넌트 핵심

state:

- `seenIndexes`: PostgreSQL에서 본 인덱스 배열
- `values`: Redis hash 결과 맵
- `index`: 입력값

라이프사이클/이벤트:

- `componentDidMount`에서 `fetchValues`, `fetchIndexes` 호출
- `handleSubmit`:
  - `POST /api/values`
  - 입력값 초기화
  - 즉시 `fetchValues`, `fetchIndexes` 재호출

렌더링:

- 제출 폼
- `Indexes I have seen` 목록
- `Calculated Values` 목록

실시간성 특성:

- 서버 push/websocket이 아닌 pull 기반
- 주기 폴링은 없고 사용자 액션 시 갱신
- 제출 직후 Worker가 아직 계산 전이면 `Nothing yet!`가 보일 수 있음

### 7.3 테스트/품질 상태

`App.test.js`는 빈 테스트 함수만 존재(실질 검증 없음).

### 7.4 프로덕션 클라이언트 이미지

`client/Dockerfile`:

1. builder 단계에서 `npm run build`
2. nginx 이미지로 정적 파일 서빙
3. `client/nginx/default.conf`에서 `try_files ... /index.html`로 SPA 라우팅 처리

---

## 8) Nginx 이미지 파일 정리

- `nginx/Dockerfile.dev`와 `nginx/Dockerfile` 내용이 동일
- 모두 `default.conf`를 `/etc/nginx/conf.d/default.conf`로 복사
- 현재 compose는 dev 파일(`Dockerfile.dev`) 사용

즉 이 저장소에선 nginx dev/prod 분리가 사실상 없다.

---

## 9) 버전/호환성 관찰

패키지 조합상 세대 차이가 섞여 있다.

- 클라이언트: React 18 + react-scripts 5
- 라우터: react-router-dom 4.3.1 (구버전 API)
- axios 0.18.0 (상당히 오래된 버전)
- 서버/워커: redis 2.8.0 (legacy API), nodemon 1.18.3 (구버전)

프로젝트 성격상 학습용으로는 문제 없지만, 현대화 관점에서는 업데이트 여지가 크다.

---

## 10) 개발자 도구 설정(.claude)

`.claude/settings.local.json`에는 로컬 에이전트 명령 허용 규칙이 포함되어 있다.

허용된 bash 패턴:

- `docker-compose ps:*`
- `docker compose:*`
- `docker volume:*`
- `git init:*`
- `git add:*`
- `git commit:*`

즉 이 저장소는 도커/기초 git 작업 중심으로 에이전트 권한을 제한해 둔 상태다.

---

## 11) 엔드투엔드 요청 플로우 (정밀)

1. 브라우저에서 `POST http://localhost:3050/api/values` 호출
2. nginx `/api` rewrite 후 `api:5000/values`로 전달
3. API:
   - 인덱스 검증(>40 거부)
   - Redis hash `values[index]="Nothing yet!"`
   - Redis channel `insert`에 index publish
   - PostgreSQL `values(number)` insert
4. Worker가 `insert` 수신
5. Worker가 fib 계산 후 Redis hash `values[index]=<결과>` 갱신
6. 브라우저가 `GET /api/values/current` 호출 시 Redis 결과 확인
7. 브라우저가 `GET /api/values/all` 호출 시 누적 입력 이력 확인

데이터 특성:

- PostgreSQL: 이력(append 성격)
- Redis hash: 최신 결과 캐시(key=index)
- Redis pub/sub: 비동기 트리거

---

## 12) 문서-코드 일치성 점검

일치:

- 서비스 책임 분리
- 엔드포인트/데이터 흐름
- 인덱스 상한 40
- nginx 경유 단일 진입점(3050)

차이/보완 포인트:

- CLAUDE.md의 “폴링” 설명 대비 실제 구현은 주기 폴링 없음
- 테스트가 실질적으로 비어 있어 문서 대비 품질 검증 체인이 약함

---

## 13) 잠재 리스크 및 개선 후보

1. 입력 검증 강화
- 정수/범위/음수/NaN 명확 거부

2. Worker 계산 안정화
- 메모이제이션 또는 반복형 계산 적용
- 메시지 파싱 실패 시 가드 추가

3. API 신뢰성
- Redis/PG 작업 에러 핸들링 및 `await`/트랜잭션 전략 정리

4. 데이터 스키마
- PostgreSQL `values` 테이블에 PK/created_at/index 제약 검토

5. 프론트 갱신 전략
- 주기 폴링 또는 서버 push(SSE/WebSocket) 도입 시 UX 개선

6. 테스트
- API 통합 테스트 + Fib UI 테스트 + 워커 단위 테스트 추가

7. 의존성 현대화
- redis/axios/nodemon/router 버전 갭 점검 및 단계적 업데이트

---

## 14) 결론

이 프로젝트는 Docker Compose 학습 목적에 맞게 **역할 분리와 비동기 처리 구조**를 깔끔하게 담고 있다.

- 외부 트래픽 단일 진입(nginx)
- 사용자 요청 처리(API)
- CPU 집약 작업 분리(worker)
- 영구 저장(PG) + 빠른 상태 저장/이벤트(Redis)

구현은 학습용으로 충분히 명확하며, 실서비스 수준으로 가려면 입력 검증/에러 처리/테스트/의존성 업데이트를 우선 강화하는 것이 합리적이다.
