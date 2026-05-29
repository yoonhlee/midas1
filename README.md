# JOBSIM — 직무 시뮬레이션 적성 탐색

취업준비생이 실제 업무 미션을 수행하고, KNOW 재직자 데이터와 비교해 자신에게 맞는 직무를 찾는 웹 서비스입니다.

---

## 전체 시스템 구조

```
KNOW 원시 데이터 (data/raw/)
        ↓
[pipeline/]  전처리 → data/processed/
        ↓
[src/mission_generation/]  미션 자동 생성 → outputs/
        ↓
[scripts/export_missions.py]  변환 → missions/scenarios/*.json
        ↓
[server.ts + src/lib/]  API 서버 (채점 · 결과 분석)
        ↓
[app/]  브라우저 UI
```

---

## 빠른 시작

### 요구사항

- Node.js 18 이상
- Python 3.11 이상 (미션 생성 시)
- OpenAI API Key

### 설치 및 실행

```bash
git clone https://github.com/yoonhlee/midas1.git
cd midas1

# 의존성 설치
npm install

# 환경변수 설정
cp .env.example .env
# .env 파일을 열어 OPENAI_API_KEY 입력

# 서버 실행
npm run dev
```

브라우저에서 `http://localhost:8080` 접속

### 환경변수

| 변수 | 설명 | 기본값 |
|------|------|--------|
| `OPENAI_API_KEY` | OpenAI API 키 (필수) | — |
| `OPENAI_EVAL_MODEL` | 채점에 사용할 모델 | `gpt-4o-mini` |
| `COMPATIBILITY_SCORE_GAMMA` | 적합도 점수 감마 계수 | `1.5` |
| `PORT` | 서버 포트 | `8080` |

---

## 파일 구조 및 역할

### `pipeline/` — KNOW 데이터 전처리 (오프라인 1회 실행)

| 파일 | 역할 |
|------|------|
| `01_parse_xml.py` | KNOW XML 파싱 → 직업별 activities/abilities/character 점수 추출 |
| `02_clustering.py` | 직업 군집화 (K-Means) |
| `03_factor_analysis.py` | 군집에서 5개 사고 축(AX1~AX5) 도출 (요인분석) |
| `04_weights.py` | 직업별 5축 가중치 계산 → `data/processed/job_weights.json` |

```bash
python pipeline/01_parse_xml.py
python pipeline/02_clustering.py
python pipeline/03_factor_analysis.py
python pipeline/04_weights.py
```

### `src/mission_generation/` — 미션 자동 생성 (오프라인 실행)

LLM을 활용해 KNOW 직업 데이터 기반의 실무 미션을 자동으로 생성합니다.

| 파일 | 역할 |
|------|------|
| `pilot_runner.py` | 전체 파이프라인 조율 (메인 진입점) |
| `profile_loader.py` | KNOW 데이터에서 직업 프로파일 로드 |
| `mission_seed_builder.py` | 직업 프로파일 → 미션 씨앗 데이터 생성 |
| `draft_generator.py` | LLM 호출 → 미션 초안 생성 |
| `validator.py` | 생성 미션 스키마·품질 검증 |
| `repair_manager.py` | 검증 실패 시 LLM 수정 요청 (최대 N회 재시도) |
| `final_assembler.py` | 검증 통과 draft → `mission_output.v1` 최종 포맷 조립, `axis_signals_derived` 계산 |
| `schema_constraints_builder.py` | LLM용 JSON 스키마 제약 조건 생성 |
| `system_decision_builder.py` | LLM 시스템 프롬프트 생성 |
| `decision_selector.py` | 미션 유형·난이도 결정 |
| `llm_runtime.py` | OpenAI API 호출 래퍼 |
| `storage.py` | 생성된 미션 파일 저장 (`outputs/`) |
| `config.py` | 전체 설정값 관리 |

### `scripts/export_missions.py` — 브릿지 스크립트

생성된 미션(`outputs/`)을 웹앱에서 읽을 수 있는 형식으로 변환합니다.

```bash
python scripts/export_missions.py
```

`missions/scenarios/*.json` 및 `missions/index.json` 갱신됩니다.

### `server.ts` + `src/lib/` — 백엔드 API 서버

Express 서버. 3개 핵심 API를 제공합니다.

| 엔드포인트 | 역할 |
|-----------|------|
| `GET /api/bootstrap` | 미션 목록 + 직업 정보 전달 |
| `POST /api/evaluate` | 사용자 답변 → LLM 채점 → AX1~AX5 점수 반환 |
| `POST /api/recommendations` | 전체 결과 집계 → 직업 적합도·추천 분석 |

| 파일 | 역할 |
|------|------|
| `src/lib/bootstrap/missionBootstrap.ts` | `missions/` 폴더 읽어 bootstrap payload 빌드 |
| `src/lib/evaluator/evaluateAnswer.ts` | 답변을 LLM에게 보내 5축 점수 + 근거 추출 |
| `src/lib/evaluator/prompts.ts` | 채점용 LLM 프롬프트 템플릿 |
| `src/lib/evaluator/schema.ts` | 채점 결과 Zod 스키마 |
| `src/lib/recommendation/engine.ts` | 5축 점수 → 직업 적합도 계산, 사분면 분류, 유사 직업 추천 |
| `src/lib/api/contracts.ts` | 모든 API 요청/응답 타입 정의 (Zod) |

### `app/` — 프론트엔드

바닐라 JS ES 모듈 기반 SPA. `#app` 컨테이너에 동적으로 렌더링합니다.

| 파일 | 역할 |
|------|------|
| `index.html` | 랜딩 페이지 + CSS + `#app` 컨테이너 |
| `main.js` | SPA 진입점. 화면 라우팅, 부트스트랩 |
| `api-client/jobsimApi.js` | 서버 API 호출 함수 모음 |
| `state/store.js` | 전역 상태 (선택 직무, 점수, 결과 등) |
| `state/flowController.js` | 화면 전환 로직, 이벤트 바인딩 |
| `state/missionProgress.js` | 현재 미션 진행 상황 계산 |
| `domain/missionsCatalog.js` | 서버 없을 때 정적 fallback으로 missions/ 직접 읽기 |
| `domain/evaluationWorkflow.js` | 채점 요청 → 결과 저장 워크플로우 |
| `components/missionScreens.js` | 직무 선택 / 미션 수행 화면 렌더링 |
| `components/resultDashboard.js` | 결과 화면 (레이더, 적합도 바, 추천) 렌더링 |
| `components/resultSections.js` | 결과 화면 (근거 카드, 사분면) 렌더링 |

### `data/processed/` — 전처리 완료 데이터

| 파일 | 역할 |
|------|------|
| `axis_mapping.json` | KNOW 항목 → AX1~AX5 매핑 테이블 |
| `job_weights.json` | 직업별 5축 가중치 |
| `cluster_weights.json` | 군집별 가중치 |
| `activities.csv` / `abilities.csv` / `clusters.csv` | 직업별 특성 점수 |

### `missions/` — 미션 데이터

| 파일 | 역할 |
|------|------|
| `index.json` | 전체 미션 목록 manifest |
| `scenarios/*.json` | 직업별 미션 상세 데이터 (`mission_output.v1` 스키마) |

---

## 5축 사고 모델 (AX1~AX5)

KNOW 재직자 데이터의 요인분석으로 도출된 5개의 사고 유형입니다.

| 축 | 이름 | 설명 |
|----|------|------|
| AX1 | 정보분석·논리 | 수치·자료를 분석하고 논리적으로 판단 |
| AX2 | 관찰·탐색 | 이상 현상 발견, 변수 탐색 |
| AX3 | 전략·판단 | 우선순위 설정, 선택지 비교 후 결정 |
| AX4 | 리더십·조직 | 역할 분담, 팀·조직 조율 |
| AX5 | 대인서비스 | 공감, 소통, 상대방 배려 |

---

## 배포

### Docker

```bash
docker-compose up --build
```

### PM2

```bash
npm run build
pm2 start ecosystem.config.cjs
```

---

## 테스트

```bash
# E2E 테스트 (Playwright)
npm run test:e2e

# 파이프라인 문법 검사
npm run pipeline:check

# 타입 검사
npm run typecheck
```
