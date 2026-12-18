# Multi-LLM Evaluation Platform

> 하나의 프롬프트를 여러 LLM에 **동시에** 보내고, 응답·응답 시간·토큰 사용량을 **한 화면에서 비교**하는 웹 서비스

[![Live Demo](https://img.shields.io/badge/Live%20Demo-CloudFront-FF9900?logo=amazonaws&logoColor=white)](https://dwxuo920pm056.cloudfront.net)
![Python](https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-Vite-61DAFB?logo=react&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20CloudFront%20%7C%20RDS-232F3E?logo=amazonaws&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)


![평가 화면](docs/demo.png)

---

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 문제 | 업무에 맞는 LLM을 고르려면 서비스마다 같은 질문을 반복 입력하고 결과를 수작업으로 비교해야 함 |
| 해결 | 프롬프트 1회 입력 → 모델 3종 **비동기 병렬 호출** → 응답·지연 시간(ms)·토큰 수를 나란히 표시하고 DB에 이력 저장 |
| 비교 모델 | Google **Gemini 2.5 Flash** · Groq **Llama 3.1 8B Instant** · Groq **Llama 3.3 70B Versatile** |
| 운영 | AWS 프리티어 범위의 3-Tier 구조로 **상시 공개 운영**, 전 구간 HTTPS |
| 배포 | GitHub Actions + AWS SSM으로 **SSH(22) 포트 없이** 자동 배포 |

---

## 주요 기능

- **다중 모델 동시 평가**: 체크박스로 모델을 골라 한 번에 실행하고, 결과는 카드 형태로 나란히 비교
- **성능 지표 측정**: 모델별 응답 지연 시간(ms)과 토큰 사용량(입력+출력)을 서버에서 측정
- **평가 이력 조회**: 모든 결과를 PostgreSQL에 저장하고, 같은 프롬프트끼리 묶어서 다시 비교
- **모델 자동 탐색·폴백**: 제공사의 모델 목록 API로 사용 가능한 모델을 조회하고, 실패하면 다음 후보 모델로 자동 전환
- **과금 방어**: 화면, 서버, 모델 호출 각 단계에 요청 제한을 적용 ([아래](#과금-방어-설계) 참고)

---

## 아키텍처

![시스템 구성도](docs/architecture.png)

```mermaid
flowchart LR
    U[사용자 브라우저] -->|HTTPS| CF[CloudFront]
    CF --> S3[(S3<br/>React 정적 파일)]
    U -->|HTTPS · api 서브도메인| NG[Nginx<br/>Let's Encrypt TLS]
    subgraph EC2 [EC2 · t3.micro]
        NG -->|리버스 프록시| FA[FastAPI<br/>asyncio · systemd]
    end
    FA -->|병렬 호출| GM[Gemini API]
    FA -->|병렬 호출| GQ[Groq API]
    FA --> RDS[(RDS PostgreSQL)]
    GH[GitHub Actions] -->|S3 sync · 캐시 무효화| S3
    GH -->|SSM Run Command| EC2
```

| 계층 | 구성 | 설계 의도 |
|---|---|---|
| Presentation | React 19 + Vite → S3 + CloudFront | 정적 호스팅으로 서버 부하 없이 HTTPS 제공 |
| Application | EC2 1대: Nginx(웹 서버) + FastAPI(WAS) | 서버 한 대 안에서 웹 서버와 WAS를 논리적으로 분리하고, FastAPI는 루프백에만 바인딩 |
| Data | RDS PostgreSQL | EC2 보안 그룹에서 오는 접속만 허용 |

> ALB, NAT Gateway, API Gateway는 고정 비용이 생겨서 검토만 하고 제외했습니다. 무료 범위에서 상시 운영하기 위한 선택입니다.

---

## 기술 스택

| 분류 | 기술 |
|---|---|
| Frontend | React 19, Vite, React Router, Axios |
| Backend | Python, FastAPI, httpx(AsyncClient), asyncio, SQLAlchemy, Pydantic, slowapi |
| LLM API | Google Gemini API, GroqCloud API (OpenAI 호환) |
| Database | Amazon RDS for PostgreSQL |
| Infra | AWS EC2, S3, CloudFront, Nginx, Let's Encrypt(Certbot), systemd |
| CI/CD | GitHub Actions, AWS Systems Manager Run Command |

---

## 기술적 포인트

### 1. 비동기 병렬 호출로 대기 시간 단축
LLM 호출은 대부분의 시간을 응답 대기에 쓰는 **I/O 바운드 작업**입니다. 그래서 `asyncio.gather`로 모델 호출을 동시에 보냅니다.

```text
순차 호출 대기 시간 = T1 + T2 + T3
병렬 호출 대기 시간 = max(T1, T2, T3)
```

모델마다 독립된 코루틴 안에서 `time.perf_counter()`로 지연 시간을 측정합니다.

### 2. 제공사별 API 차이를 어댑터로 통일
Gemini와 Groq는 요청 형식과 토큰 필드가 서로 다릅니다. 제공사별 호출 함수가 항상 `(응답 텍스트, 총 토큰 수)`를 반환하도록 통일해서, 상위 로직은 제공사를 신경 쓰지 않게 했습니다.

### 3. 전 구간 HTTPS와 무포트(port-less) 배포
- **문제**: 프론트엔드는 HTTPS(CloudFront)인데 API가 HTTP라서, 브라우저가 Mixed Content로 요청을 차단
- **해결**: 도메인을 구입하고 API 서브도메인을 EC2에 연결 → Nginx에 Let's Encrypt 인증서 적용 → HTTP(80)를 HTTPS(443)로 리다이렉트
- **배포**: GitHub 러너는 실행할 때마다 IP가 바뀌어서 보안 그룹으로 SSH를 허용하기 어려움 → **SSM Run Command**로 배포 명령을 전달하고 **22번 포트는 완전히 닫음**
- 서버 프로세스는 systemd 서비스로 등록해서, 재부팅이나 비정상 종료 뒤에도 자동으로 다시 실행

### 과금 방어 설계
누구나 접속할 수 있는 주소에 종량제 API를 연결했기 때문에, 비용이 새는 경로를 계층마다 막았습니다.

| 계층 | 적용 기법 | 방어 대상 |
|---|---|---|
| 프론트엔드 | 입력 1,000자 제한, 실행 후 10초 쿨다운 | 장문 입력, 연속 클릭 |
| 백엔드 | 입력 길이 재검증, IP당 분당 5회 제한(초과 시 HTTP 429) | 화면을 거치지 않는 직접 호출 |
| 모델 호출 | 최대 출력 600토큰 | 호출 1회당 비용 증가 |
| 인프라 | 무료 등급 모델과 프리티어 자원만 사용 | 고정 운영 비용 |

---

## 실험 결과

성격이 다른 프롬프트 3개를 같은 조건(temperature 0.7, 최대 출력 600토큰)으로 실행해 측정했습니다.

| 프롬프트 | Gemini 2.5 Flash | Llama 3.1 8B | Llama 3.3 70B |
|---|---|---|---|
| P1. 최신 IT 보안 이슈 (시의성) | 23,892 ms | 1,855 ms | 1,469 ms |
| P2. 컴파일러 설명 (개념) | 13,957 ms | 1,472 ms | 1,497 ms |
| P3. 클라우드 장단점 요약 (형식) | 6,529 ms | 979 ms | 1,064 ms |
| **평균** | **14,793 ms** | **1,435 ms** | **1,343 ms** |

| 프롬프트 | 순차 호출 (합) | 병렬 호출 (최댓값) | 단축률 |
|---|---|---|---|
| P1 | 27,216 ms | 23,892 ms | 12.2% |
| P2 | 16,926 ms | 13,957 ms | 17.5% |
| P3 | 8,572 ms | 6,529 ms | 23.8% |

**관찰한 점**
- Groq의 두 모델은 크기가 약 9배 차이 나지만, 둘 다 **2초 이내**로 비슷한 속도를 보였습니다.
- 병렬 호출의 효과는 **가장 느린 모델**이 결정합니다. 그래서 응답이 도착하는 순서대로 보여 주는 스트리밍 출력이 다음 개선 과제입니다.
- P1과 P2에서 Groq 모델의 답변이 **600토큰 상한에 걸려 잘렸습니다.** 비용을 막으려고 둔 제한과 답변의 완결성이 서로 부딪히는 지점입니다.
- 최신 정보를 묻는 P1에서는 세 모델 모두 날짜나 금액을 틀리게 말하는 **환각**이 나타났습니다. 모델을 고를 때 속도만큼 사실성도 평가해야 한다는 근거가 됩니다.

> 프롬프트마다 1회씩 측정한 값이라 통계적으로 일반화하기에는 한계가 있습니다.

---

## 트러블슈팅

| 문제 | 원인 | 해결 |
|---|---|---|
| Amazon Bedrock 호출 불가 | 신규 계정의 호출 할당량 제한이 해제되지 않음 | Gemini와 Groq API를 직접 연동하는 구조로 변경 (어댑터 패턴) |
| Gemini 응답 약 29초 | 2.5 모델에 기본으로 켜진 내부 추론(thinking)과 타임아웃 뒤 폴백에 걸린 시간 | `thinkingBudget: 0`, 요청 타임아웃 25초 → 12초 |
| 브라우저에서 API 요청 차단 | HTTPS 페이지에서 HTTP API를 호출 (Mixed Content) | 도메인 연결, Nginx와 Let's Encrypt로 HTTPS 적용 |
| 모델 지원 종료로 호출 실패 | 제공사가 모델 버전을 변경하거나 폐기 | 모델 목록 API로 자동 탐색하고 우선순위대로 폴백 |
| CI 배포를 위해 SSH 포트를 열어야 하는 문제 | GitHub 러너의 IP가 실행마다 바뀜 | SSM Run Command로 배포하고 22번 포트를 닫음 |

---

## API

| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/mock-bedrock-eval/` | 선택한 모델들에 프롬프트를 병렬 전송하고 결과를 저장·반환 (IP당 분당 5회) |
| `GET` | `/evaluations/?skip=0&limit=100` | 저장된 평가 이력 조회 |
| `GET` | `/` · `/test-db` | 헬스 체크, DB 연결 확인 |

<details>
<summary>요청 · 응답 예시</summary>

**Request** `POST /mock-bedrock-eval/`

```json
{
  "models": ["Gemini-2.5-Flash", "Groq-Llama-3.1-8B", "Groq-Llama-3.3-70B"],
  "prompt": "클라우드 컴퓨팅의 장단점을 3가지로 요약해줘."
}
```

**Response** (일부)

```json
[
  {
    "id": 162,
    "model_name": "Gemini-2.5-Flash",
    "prompt": "클라우드 컴퓨팅의 장단점을 3가지로 요약해줘.",
    "response": "클라우드 컴퓨팅의 장단점을 각각 3가지로 요약해 드립니다. ...",
    "processing_time_ms": 6529,
    "token_count": 372,
    "created_at": "2026-11-10T14:05:00+09:00"
  }
]
```
</details>

> 엔드포인트 이름의 `mock-bedrock`은 초기 계획(Amazon Bedrock)의 흔적입니다. 지금은 실제 Gemini와 Groq API를 호출합니다.

---

## 프로젝트 구조

```text
bedrock-eval-platform/
├── backend/
│   ├── main.py          # FastAPI 앱, 병렬 호출, 모델 탐색·폴백, 요청 제한
│   ├── database.py      # SQLAlchemy 엔진·세션 (환경 변수 기반)
│   ├── models.py        # llm_eval_results 테이블
│   └── schemas.py       # Pydantic 요청·응답 스키마
├── frontend/
│   └── src/pages/
│       ├── LandingPage.jsx
│       └── Dashboard.jsx  # 모델 선택, 실행, 결과 카드, 이력 조회
└── .github/workflows/
    ├── deploy-frontend.yml  # 빌드 → S3 sync → CloudFront 캐시 무효화
    └── deploy-backend.yml   # SSM Run Command → git pull → systemctl restart
```

---

## 로컬 실행

```bash
# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r ../requirements.txt
# backend/.env 파일에 아래 환경 변수 입력
uvicorn main:app --reload

# Frontend
cd frontend
npm install
VITE_API_BASE_URL=http://localhost:8000 npm run dev
```

| 환경 변수 | 설명 |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio API 키 |
| `GROQ_API_KEY` | GroqCloud API 키 |
| `DB_USER` · `DB_PASSWORD` · `DB_HOST` · `DB_PORT` · `DB_NAME` | PostgreSQL 접속 정보 |

---

## 향후 개선

- [ ] 실제로 응답한 모델 ID와 종료 사유(`finish_reason`) 저장 → 폴백과 답변 잘림을 구분
- [ ] 스트리밍 출력으로 먼저 도착한 응답부터 표시
- [ ] 프롬프트 유형별 반복 측정, 평균·분포 통계
- [ ] 토큰 단가를 반영한 비용 환산, 사용자 품질 평가 기능

---

## 개발자

📧 evergreen3579@naver.com
