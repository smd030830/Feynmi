# Feynmi (파인마이)

> 내 말로 설명하면, AI가 이해도를 판정해 주는 학습 서비스

🏆 **명지전문대학 컴퓨터공학과 2026 졸업작품전시회 3학년 동상**

강의자료를 올리면 AI가 핵심 개념을 뽑고, 학습자가 자기 말로 설명한 답변을 자료와 비교해 평가합니다. 빠진 내용과 잘못 이해한 내용을 짚어 주고, 추가 질문과 다음 학습으로 이어집니다.

- **개발 기간:** 2026.10 – 2026.11 (팀 프로젝트, 삼명초과)
- **대상:** 전공 수업을 복습하는 대학생 (PC 웹)
- **바로가기:** [주요 화면](#주요-화면) · [시스템 구조](#시스템-구조) · [남궁능 담당 부분](#남궁능-담당-부분) · [실행 방법](#다른-pc에서-처음-실행하기)

## 주요 화면

| 학습자료 업로드와 분석 | 내 말로 설명하기 |
|---|---|
| ![학습자료를 올리고 분석 상태와 이해도를 확인하는 프로젝트 화면](docs/images/project.png) | ![AI의 질문에 글이나 음성으로 답하는 학습 화면](docs/images/session.png) |
| **학습 결과와 오개념 교정** | **학습기록** |
| ![이해도 변화와 오개념 교정 전후를 보여주는 결과 화면](docs/images/result.png) | ![지난 학습의 이해도를 모아 보는 학습기록 화면](docs/images/records.png) |

## 주요 기능

| 기능 | 내용 |
|---|---|
| 자료 분석 | PDF, PPTX, HWP, HWPX, DOCX, TXT, 이미지에서 글자를 추출하고 자료마다 핵심 개념 1~10개 생성 |
| 이해도 판정 | 개념별로 이해, 부분 이해, 오개념, 미학습을 구분하고 0~100% 점수와 근거 제시 |
| 추가 질문 | 부족한 부분을 최대 5개 질문으로 확인하고, 100%에 도달하면 바로 종료 |
| 학습 보조 | 정답을 알려주지 않는 2단계 힌트, 한국어 음성 입력, 답변 확신도 선택 |
| 학습 관리 | 점수 변화와 학습기록 보관, 취약한 개념 중심의 다음 학습 추천 |

**판정 방식:** AI는 핵심 요소별로 충족, 부분, 누락, 모순만 판단합니다. 최종 상태와 점수는 [정해진 코드 규칙](docs/prd.md)으로 계산합니다.

## 시스템 구조

```mermaid
flowchart LR
  FE["Next.js 웹"] -->|로그인| FA["Firebase Authentication"]
  FE -->|API 요청| API["FastAPI"]
  FE -->|원본 업로드| GCS[("Cloud Storage")]
  API -->|분석 작업 등록| Q["Cloud Tasks"]
  Q -->|분석 실행| API
  API --> DB[("PostgreSQL + pgvector")]
  API -->|개념 추출, 답변 평가, 임베딩| AI["LLM API"]
  API -->|원본 읽기| GCS
```

| 분야 | 기술 |
|---|---|
| 프론트엔드 | Next.js, React, TypeScript |
| 백엔드 | Python, FastAPI, SQLAlchemy 2, Alembic |
| 데이터 | PostgreSQL 18, pgvector, Cloud Storage |
| 인증 | Firebase Authentication |
| 배포·품질 | Docker Compose, GitHub Actions, Vercel, Cloud Run, pytest |

자세한 내용은 [기획서](docs/prd.md)와 [아키텍처 문서](docs/architecture.md)에 있습니다.

## 남궁능 담당 부분

| 구현 내용 | 해결한 문제 |
|---|---|
| 자료 삭제 후 학습기록 보존 | 자료를 지우면 기록까지 사라지던 구조를 바꿔, 기록을 계속 열람하고 개별 삭제할 수 있게 함 |
| 로그인 세션 만료와 접근 제한 검증 | 3시간 동안 활동이 없으면 세션을 만료하고, 만료와 계정 간 접근 제한을 테스트로 확인 |
| 학습 힌트와 판정 근거 | 막혔을 때 정답 대신 힌트를 주고, 제출 후 판정 근거를 자세히 볼 수 있게 함 |
| 오개념 교정 전후 비교 | 처음 설명과 바로잡은 설명을 나란히 보여주고, 답변 확신도를 함께 기록 |
| DB 스키마 변경 | 위 기능에 필요한 Alembic 마이그레이션 등 6건 작성 |

---

## 다른 PC에서 처음 실행하기

Git에는 소스·잠금 파일·Docker 설정과 환경변수 예시만 포함됩니다. `.env`, `.env.llm`, Firebase 관리자 인증, 이 PC의 업로드 원본과 DB 데이터, IntelliJ 실행 설정은 포함되지 않습니다. 저장소를 받는 것만으로 모든 기능이 즉시 실행되지는 않습니다.

1. Git과 Docker Desktop을 설치하고 Docker Desktop을 실행합니다. 개발 도구 버전은 `mise.toml`을 따릅니다. 프론트엔드를 호스트에서 실행한다면 Node.js 24와 pnpm이 필요합니다. 아래 전체 Docker 실행 방식은 호스트 Node.js·Python 설치 없이 사용할 수 있습니다.
2. 저장소 루트에서 `.env.example`을 `.env`로, `.env.llm.example`을 `.env.llm`으로 복사합니다. 파일 복사는 처음 한 번만 하며 기존 개인 설정을 덮어쓰지 않습니다.
3. `.env`에 사용할 Firebase 프로젝트의 Web 설정을 넣고, Firebase 콘솔에서 이메일·Google 로그인과 `localhost` 승인 도메인을 설정합니다. `FIREBASE_PROJECT_ID`와 `NEXT_PUBLIC_FIREBASE_PROJECT_ID`는 같아야 합니다. 기존 Firebase 프로젝트를 함께 사용하거나 각자 개발용 프로젝트를 만들 수 있습니다.
4. `.env.llm`에 본인의 OpenRouter 키와 다음 모델 설정을 넣습니다. 키는 별도 안전한 경로로 관리하고 Git에 넣지 않습니다.

```dotenv
LLM_BASE_URL=https://openrouter.ai/api/v1
LLM_CONCEPT_EXTRACTION_MODEL=openai/gpt-6-luna
LLM_CONCEPT_EXTRACTION_EFFORT=medium
LLM_ASSESSMENT_MODEL=openai/gpt-6-luna
LLM_ASSESSMENT_EFFORT=medium
LLM_EMBEDDING_MODEL=openai/text-embedding-3-small
```

모델 선택 기준은 [PRD 9.2](docs/prd.md#92-ai-모델과-파라미터)를 따릅니다. 키를 비우면 AI 분석은 재시도 가능한 실패로 표시되며 개념은 만들어지지 않습니다. 실제 분석·평가는 API 비용이 발생합니다.

5. `GCS_BUCKET`을 비우면 로컬 파일 저장소를 사용합니다. 저장소 루트에서 전체 서비스를 실행합니다.

```sh
docker compose up -d --build --wait
```

[화면](http://localhost:3000)과 [API 상태](http://localhost:8000/health)를 확인합니다. 첫 실행은 이미지·패키지를 내려받아 시간이 걸립니다. DB는 자동 마이그레이션되고 각 PC의 Docker 볼륨에 저장됩니다. 기존 학습자료와 기록은 새 PC에 자동 복사되지 않습니다.

일반 로그인·학습과 달리 모든 기기 로그아웃·Firebase 회원 삭제·운영 GCS·프로필 이미지 기능은 관리자 인증이나 실제 버킷 설정이 추가로 필요합니다. 관리자 인증 파일은 컨테이너에서도 읽을 수 있도록 별도로 연결해야 합니다. 이 설정 없이 모든 계정 관리 기능까지 동작한다고 볼 수 없습니다.

종료는 `docker compose stop`으로 합니다. 데이터 볼륨을 지우는 종료 옵션은 사용하지 않습니다. IntelliJ 실행 설정은 Git에서 제외하므로 다른 PC에서는 아래 명령을 사용하거나 실행 설정을 직접 만듭니다.

## 개인 설정

저장소 루트의 `.env.example`을 `.env`로 복사하고 Firebase 값을 채웁니다.
`NEXT_PUBLIC_API_BASE_URL`은 로컬에서 `http://localhost:8000`을 사용합니다.
`.env`와 개인 IDE·에이전트 설정(`.idea`, `.vscode`, `.run`, `.claude`, `.codex`)은
Git 추적에서 제외합니다. 실행 설정은 각 PC에 유지하며 공유할 환경변수 이름은
값이 없는 `.env.example`에 추가합니다.

## IntelliJ 프론트엔드 실행 (Windows)

`mise.toml` 기준의 Node.js와 pnpm을 설치하고, `apps/frontend`에서
`pnpm install --frozen-lockfile`로 의존성을 설치합니다.

- 시작: IntelliJ 실행 설정 `Frontend dev` 또는 `pnpm dev`
- 종료: IntelliJ 실행 설정 `Frontend stop` 또는 `pnpm dev:stop`

명령은 `apps/frontend` 폴더에서 실행합니다. 종료 설정은 이 프로젝트 경로의
Next.js 개발 서버와 자식 프로세스만 종료하며, 서버가 이미 꺼져 있으면 그대로 끝납니다.
IntelliJ에서 시작한 서버는 실행 창의 정지(■) 버튼으로도 종료할 수 있습니다.

## IntelliJ 백엔드와 DB 실행 (Windows)

Docker Desktop을 먼저 실행하고, 저장소 루트의 `.env`에 Firebase 설정을 넣습니다.
IntelliJ 상단 실행 설정에서 다음 항목을 선택한 뒤 Run(▶)을 누릅니다.

| 실행 설정 | 동작 |
|---|---|
| `Backend start` | PostgreSQL과 FastAPI 컨테이너 시작, DB 마이그레이션 적용 |
| `Backend stop` | 백엔드와 DB 컨테이너 정지, 저장된 데이터 유지 |

앱을 사용하려면 `Backend start` 실행 후 `Frontend dev`를 실행합니다.
종료할 때는 `Frontend stop`과 `Backend stop`을 각각 실행합니다.
백엔드는 백그라운드 컨테이너로 실행되므로 시작 명령이 완료되어도 계속 켜져 있습니다.
백엔드를 끌 때는 IntelliJ의 ■ 버튼 대신 `Backend stop`을 실행합니다.

API 문서는 http://localhost:8000/docs 에서 확인할 수 있습니다.

## 학습자료 업로드와 분석 시험

자료를 올리면 글자 추출(그림은 OCR) → 조각·임베딩 저장 → 개념 추출까지 백엔드가 처리합니다.

**준비**

- 저장소 루트 `.env.llm`에 AI 키와 모델을 넣습니다(`.env.llm.example` 참고).
  없으면 업로드와 글자 추출까지만 되고 개념은 만들어지지 않습니다.
- `.env`의 `GCS_BUCKET`을 비워 두면 원본을 로컬 GCS 에뮬레이터(compose의 `gcs` 서비스)에 보관합니다.
  개발용 버킷이나 클라우드 설정 없이 시험할 수 있습니다. 버킷을 넣으면 그 버킷을 씁니다.

**실행**

`Backend start` → `Frontend dev` 순서로 실행합니다. `Backend start`는 DB, GCS 에뮬레이터, 백엔드를 함께 켜고
백엔드 의존성(파서·OCR 라이브러리, Tesseract)이 바뀌었으면 이미지를 다시 만듭니다.
pull 뒤 첫 실행은 이미지 빌드로 몇 분 걸릴 수 있습니다. 이미 켜 둔 `Frontend dev`가 있으면 pull 뒤에 다시 시작합니다(이전 화면 코드가 남아 업로드가 404로 실패할 수 있음).
터미널에서는 저장소 루트에서 `docker compose up -d --build --wait db gcs backend`로 같은 동작을 합니다.

**화면에서 확인**

1. 로그인 → 프로젝트 만들기 → 학습자료 탭에서 파일을 끌어다 놓거나 `학습자료 업로드`를 누릅니다.
   PDF, PPTX, HWP, HWPX, DOCX, TXT, PNG, JPG, HEIC를 여러 개 한 번에 올릴 수 있습니다(파일당 50MB).
2. 처음 올릴 때 외부 AI 전송 안내에 동의합니다.
3. 상태가 `업로드 중 → 분석 대기 → 글자 추출 중 → 개념 생성 중 → 분석 완료`로 바뀝니다.
   그림이 많은 자료는 1~2분 걸립니다. 실패하면 사유와 `재시도` 버튼이 나옵니다.
4. 개념 탭에서 개념을 확인하고 `학습하기`로 설명 학습을 시작합니다.

**DB에서 확인 (선택)**

IntelliJ Database 창에서 PostgreSQL `localhost:5432`, 사용자·비밀번호 `feynmi`, DB `feynmi`로 연결합니다.

```sql
-- 자료별 쪽·조각 수와 임베딩 차원(1536)
select m.title, m.page_count as 쪽, count(c.id) as 조각, min(vector_dims(c.embedding)) as 차원
from materials m left join chunks c on c.material_id = m.id
group by m.id order by m.created_at desc;

-- 개념과 요소 수
select k.title as 개념, count(e.id) as 요소
from concepts k left join concept_elements e on e.concept_id = k.id
group by k.id order by k.material_id, k.ordinal;
```
터미널에서는 `apps/frontend`에서 `pnpm backend:start`, `pnpm backend:stop`으로도 실행할 수 있습니다.

운영 배포 절차와 공개 환경 검증 항목은 [배포 문서](docs/deployment.md)를 참고합니다.

일반 로그인·첫 계정 연결은 Firebase Web API 키와 로그인 사용자의 ID 토큰으로 확인합니다. 로컬 compose는 `NEXT_PUBLIC_FIREBASE_API_KEY`를 백엔드에도 전달합니다. 모든 기기 로그아웃·Firebase 계정 삭제·운영 GCS 작업은 별도로 관리자 인증이 필요합니다.
