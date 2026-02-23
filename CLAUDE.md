# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

Docker를 이용한 다중 컨테이너 Fibonacci 계산 앱. 사용자가 인덱스를 입력하면 해당 피보나치 값을 비동기로 계산하여 보여준다. Docker Compose 학습 목적의 프로젝트.

## 개발 환경 실행

```bash
# 전체 스택 시작 (루트 디렉토리에서)
docker-compose up --build

# 백그라운드 실행
docker-compose up -d --build

# 종료
docker-compose down
```

앱은 `http://localhost:3050` 에서 접근 가능.

## 클라이언트 테스트

```bash
cd client
npm install
npm test          # 테스트 실행 (watch 모드)
npm test -- --watchAll=false  # 단일 실행
```

## 아키텍처

```
브라우저 → nginx(:3050) → client(React, :3000) / api(Express, :5000)
                                                        ↓
                                               Redis + PostgreSQL
                                                        ↓
                                                   worker(Node.js)
```

### 서비스별 역할

- **nginx**: 리버스 프록시. `/api/*` 요청은 Express API로, 나머지는 React 클라이언트로 라우팅. `/ws`는 React HMR 웹소켓용.
- **client** (`client/`): Create React App 기반 프론트엔드. `Fib.js`가 핵심 컴포넌트로 `/api/values/*` 엔드포인트를 axios로 호출.
- **api** (`server/`): Express 서버. 인덱스를 받아 Redis에 `"Nothing yet!"` 저장, `insert` 채널에 publish, PostgreSQL에 인덱스 기록.
- **worker** (`worker/`): Redis `insert` 채널 구독. 메시지 수신 시 재귀 피보나치 계산 후 Redis hash에 결과 저장.
- **postgres**: 제출된 인덱스 영구 저장 (`values` 테이블).
- **redis**: 계산 결과 캐시 (hash) + pub/sub 채널 역할.

### 데이터 흐름

1. 사용자가 인덱스 제출 → `POST /api/values`
2. API: Redis hash에 `"Nothing yet!"` 저장, Redis에 `insert` 이벤트 publish, PostgreSQL에 인덱스 insert
3. Worker: Redis `insert` 구독 → 피보나치 계산 → Redis hash 업데이트
4. 프론트엔드: `GET /api/values/current` (Redis), `GET /api/values/all` (PostgreSQL) 폴링

### 환경변수

`server/keys.js`와 `worker/keys.js`가 환경변수를 읽어 각 서비스에 주입. `docker-compose.yml`에서 설정됨. 인덱스 40 초과 시 422 에러 반환 (worker의 재귀 피보나치가 느리기 때문).
