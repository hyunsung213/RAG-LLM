# RAG_LLM

<!-- portfolio:features:start -->
## 이응 — AI 한국어 문화 표현 튜터

> 외국인 학습자가 '정'·'눈치' 같은 문화 표현으로 작문하면 사전·말뭉치 RAG로 문법·의미를 교정하고 상황별 표현을 제안하는 웹 서비스임

중급 이상 외국인 한국어 학습자가 '정', '서운하다', '체면'처럼 문화와 얽힌 표현을 직접 써 보며 익히도록 만든 학습 서비스다. 학습자는 오늘의 표현을 배우고 그 표현으로 문장을 쓴 뒤, AI에게서 문법·의미 판정과 공적·사적·반격식 상황별 추천 문장을 받는다. 피드백은 한국어기초사전·우리말샘 정의와 모두의 말뭉치 구어체 예문을 ChromaDB에서 검색해 근거로 붙이고 Gemini로 생성한다. 프론트엔드(Next.js), 메인 백엔드(Express), RAG 서버(Flask) 세 저장소로 나뉜다.

- **기간:** 2026.05.01 – 2026.06.26
- **형태:** 팀 프로젝트 · 공모전
- **내 역할:** 프론트엔드·메인 백엔드 저장소 커밋 전부(17/17), RAG 서버 저장소 커밋 7/11(배포 번들·의미 검증 레이어·TPO 문장 보정)
- **진행 상태:** 완성
- **저장소:** [culture_frontend](https://github.com/hyunsung213/culture_frontend) (프론트엔드) · [culture_backend](https://github.com/hyunsung213/culture_backend) (백엔드) · [RAG-LLM](https://github.com/hyunsung213/RAG-LLM) (AI 서버)
- **배포:** https://culture-frontend-eosin.vercel.app/
- **이 저장소:** AI 서버

### 주요 기능

#### 학습 흐름

- **오늘의 문화 표현** — 등록된 문화 어휘 30개 중 아직 완료하지 않은 단어를 순서대로 골라 보여 주고, 완료 개수/전체 개수로 진행률을 표시한다. 모두 끝내면 완료 상태를 알려 준다.
- **뜻·예문 학습** — 표현의 로마자 표기, 영어 제목, 한·영 짧은 뜻, 사용 팁, 문화 설명, 예문, 자주 쓰는 패턴을 단계 화면으로 보여 준다.
- **작문·AI 피드백** — 학습자가 해당 표현으로 문장을 쓰면 백엔드를 거쳐 RAG 서버로 보내고, 문법 판정·의미 판정과 출처([한국어기초사전]·[우리말샘]·[모두의 말뭉치])가 붙은 이유, 수정 제안을 화면에 보여 준다.
- **상황별 표현 제안** — 같은 문장을 공적(격식체)·사적(반말)·반격식(부드러운 존댓말) 세 가지 말투로 바꿔 제시하고 가장 어울리는 상황을 표시한다. 원문의 사건·대상·장소는 유지하고 말투만 바꾼다.
- **학습 완료·자동 저장** — 학습을 마치면 추천받은 자연스러운 표현을 학습 사전에 자동 저장하고 학습 완료 기록을 남긴 뒤 완료 화면을 띄운다.

#### 학습 사전 · 계정

- **학습 사전** — '저장한 표현' 탭과 '전체 단어' 탭으로 나눠 보여 준다. 저장 표현은 단어 기준으로 중복을 걸러 표시하고 새로고침할 수 있다.
- **복습·진행 초기화** — 이미 배운 단어를 골라 다시 학습할 수 있고, 학습 기록을 모두 지워 처음부터 다시 시작할 수 있다.
- **회원가입·로그인** — 아이디·비밀번호와 비밀번호 찾기용 질문·답으로 가입한다. 비밀번호와 답은 scrypt로 해시하고, 로그인하면 Node crypto로 직접 구현한 HS256 JWT를 발급한다.
- **비밀번호 찾기** — 아이디로 가입 때 정한 질문을 불러오고, 답이 맞으면 재설정 전용 토큰을 받아 새 비밀번호로 바꾼다.
- **한/영 UI 전환** — 마이페이지에서 화면 언어를 한국어·영어로 바꾸며, 선택은 브라우저에 저장된다. 마이페이지에서는 아이디 확인·비밀번호 변경·로그아웃도 할 수 있다.

#### RAG 피드백 서버

- **사전 근거 검색** — 문장에서 대상 문화 어휘를 찾고, 정확히 일치하는 단어 문서는 ChromaDB 메타데이터로 먼저 조회한다. 그다음 한국어기초사전 3건·우리말샘 3건·기타 2건 비율로 섞어 최대 6건의 사전 근거를 고른다.
- **구어체 예문 검색** — 모두의 말뭉치 색인에서 대상 단어 일치(+6), 관련 패턴(+4), 키워드(+2), 적정 길이(+2) 등 점수 규칙으로 구어체 예문 5건을 골라 말투 참고 근거로 쓴다.
- **LLM 피드백 생성** — 사전 근거·구어체 예문·TPO 기준을 프롬프트에 넣어 Gemini 2.5 Flash로 문법·의미·TPO 판정 JSON을 생성한다. 환경 변수로 OpenAI(gpt-4.1-mini)로 바꿀 수 있다.
- **의미 검증 레이어** — 단어별 사전 정의·예문·제외 의미를 묶은 의미 프로필로 문장 맥락의 오용을 찾아내고, 이 판정이 더 강하면 LLM 결과를 '의미 오류'로 덮어쓴다.
- **문장 보정·대체 응답** — 추천 문장의 ㅂ불규칙 어미·띄어쓰기 오류를 규칙으로 고친다. API 키가 없거나 LLM 호출이 실패하면 사전 근거와 규칙 기반 말투 변환으로 대체 피드백을 만든다.
- **상태·디버그 API** — /health는 API 키·ChromaDB·말뭉치 색인·설정 파일 준비 여부를 점검해 ok/degraded를 돌려주고, /feedback/debug는 검색된 사전 문서와 예문을 피드백과 함께 반환한다.

#### 데이터 파이프라인

- **사전 수집·정규화** — 문화 어휘 30개 시드 목록으로 한국어기초사전·우리말샘 오픈 API를 호출해 결과를 모으고, 정의·표현 단위로 정규화해 RAG 문서로 만든다.
- **사전 문서 검증** — RAG 문서를 규칙으로 검사해 채택·반려·검토 필요로 나눈다. 검증 결과 파일 기준 337건 중 98건을 채택했다.
- **벡터 인덱스 구축** — 채택된 사전 문서를 gemini-embedding-001로 임베딩해 ChromaDB 컬렉션(ieung_rag)에 저장한다.
- **말뭉치 정제·색인** — 모두의 말뭉치(일상 대화 2021\~2024, 온라인 대화 2021) 약 984만 행에서 중복·짧은 발화·기호뿐인 행 등을 걸러 약 515만 행으로 정제하고, 단어·범주·관계별 검색 색인을 만든다.
- **기능 자동 검정** — 30개 단어 x 3개 오류 유형 = 90문장으로 대상 단어 감지·문법·의미 판정을 자동 채점한다. LLM 호출을 끈 모드에서 의미 검증 레이어 도입 전 32/90, 도입 후 89/90 통과로 기록됐다.

#### 메인 백엔드

- **피드백 중계·저장** — 작문을 RAG 서버 /feedback에 30초 제한으로 요청하고, 원문(UserSentence)과 판정 결과(FeedbackResult)를 DB에 저장한다. RAG 서버가 응답하지 않으면 기본 피드백을 돌려준다.
- **학습 기록·저장 표현** — 학습 시작·완료 기록 생성, 내 기록 조회·초기화, 표현 저장·조회 API를 JWT 인증 뒤에 둔다. 단어 조회 API는 비로그인도 허용한다.
- **LLM 서버 연결 확인** — /llmHealth로 RAG 서버 연결 여부와 응답 시간을 확인한다. 허용할 프론트엔드 주소(CORS)는 환경 변수 목록으로 관리한다.

### 구조

- 프론트엔드: Next.js 16(App Router) + React 19 + Tailwind CSS 4 + Framer Motion — 모바일 프레임 형태의 단계별 학습 화면, Context로 인증·언어·화면 전환 상태 관리
- 백엔드: Express 4 + TypeScript + Sequelize — 인증(scrypt·HS256 JWT 직접 구현), 단어·학습 기록·저장 표현 API, RAG 서버 중계
- DB: PostgreSQL(Sequelize, pg) — User, Word, WordExample, WordUsagePattern, UserSentence, FeedbackResult, SavedExpression, LearningLog
- RAG 서버: Python Flask + gunicorn — /feedback, /feedback/debug, /health, /config. ChromaDB 사전 검색 + 말뭉치 예문 검색 + 의미 검증 + LLM 생성
- AI/외부 API: Gemini 2.5 Flash(생성), gemini-embedding-001(임베딩), OpenAI 대체 경로, 한국어기초사전·우리말샘 오픈 API, 모두의 말뭉치
- 배포: 프론트엔드 Vercel(핑 워크플로에 URL 기재), RAG 서버 Render Docker(render.yaml), GitHub Actions로 5분마다 서비스 핑

### 기술 스택

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Framer Motion` · `Express` · `Sequelize` · `PostgreSQL` · `Flask` · `ChromaDB` · `Gemini API` · `Docker` · `Render` · `Vercel`

<!-- portfolio:features:end -->


현재 실행에 필요한 전과정은 [ieung_service](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service) 폴더 안에 모아두었습니다.

이 폴더 안에는 아래가 함께 들어 있습니다.

- 사전 수집/정규화/검증/임베딩
- 모두의 말뭉치 정제/라벨링/검색 인덱스
- 최종 피드백 생성
- Flask 마이크로서버
- `output`, `raw_data`, `chroma_db`
- 설정 파일과 seed 파일

## 핵심 폴더

- [ieung_service](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service)
- [dictionary_pipeline](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\dictionary_pipeline)
- [spoken_labeling](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\spoken_labeling)
- [api_server](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\api_server)

## 직접 수정하는 파일

- [seed_cultural_words.csv](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\seed_cultural_words.csv)
- [spoken_search_config.json](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\spoken_search_config.json)
- [tpo_config.json](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\tpo_config.json)
- [generate_feedback.py](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\generate_feedback.py)
- [feedback_pipeline.py](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\feedback_pipeline.py)
- [server.py](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\ieung_service\server.py)

## 서버 엔드포인트

- `GET /health`
- `GET /config`
- `POST /feedback`
- `POST /feedback/debug`

## 실행 예시

패키지 설치:

```bash
pip install -r requirements.txt
```

Flask 서버 실행:

```bash
python ieung_service/server.py
```

자세한 실행 순서는 [RUN_ORDER.md](C:\Users\SHIN HYUN SEONG\Desktop\RAG_LLM\RUN_ORDER.md)를 보면 됩니다.
