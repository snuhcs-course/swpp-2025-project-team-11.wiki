# 2025-09-22(22:10 - 22:48)

## 🧑‍💻김소원(PM)

✅Today:

스케쥴 조정

스크럼 슬라이드 작성 및 발표

https://docs.google.com/presentation/d/1Z-p-6bjc6105J7GMmaipXpRtha6z2jcy96ja_KM0sEI/edit?usp=sharing

🛠️Tomorrow:

백엔드 가상환경 설정, 서버 구조 설계 구상

코드 리뷰 AI 선정 (코드 래빗 or 코파일럿 AI)

🆘⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

스크럼 첫날

🛠️Tomorrow:

안드로이드 라이브러리 조사 및 선정, 안드로이드 스터디 자료 선정

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

스크럼 첫날

🛠️Tomorrow:

안드로이드 라이브러리 조사 및 선정, 안드로이드 스터디 자료 선정

⚠️Blockers:

## 🧑‍💻우수연

✅Today:

스크럼 첫날

🛠️Tomorrow:

백엔드 가상환경 설정 및 장고 스터디

⚠️Blockers:

## 🧑‍💻이상우

✅Today:

스크럼 첫날

🛠️Tomorrow:

앱 플로우 및 UI 디자인 구상

⚠️Blockers:


## 회의 내용 요약

앞으로 프로젝트 방향에 대한 논의

소원)

TA 공지 → iteration 1까지 key feature 구현 및 워킹 데모 제작

iteration 1까지 로그인, 메일 조회, 메일 발송, LLM 메일 작성 구현

서버 배포, 디자인 문서, 요구사항 문서 작성해야 함.

소원) 

예상 서비스 구조 및 기술 스택 발표(슬라이드 참고)

```mermaid
---
config:
  theme: mc
  layout: elk
---
flowchart LR
 subgraph APP["Android App (MVVM)"]
        UI["View"]
        AVM["ViewModels"]
        AREPO["Repository"]
  end
 subgraph RAG["Retrieval Layer"]
        VDB[("Vector DB")]
  end
 subgraph SEC["Security"]
        TOK["Encrypted OAuth Tokens"]
        PII["Prompt Guards / PII Filters"]
  end
    APP -- Retrofit(JSON) --> API["Django REST API"]
    API -- ORM --> PG[("PostgreSQL")]
    API -- vector search --> VDB
    API -- invoke --> AGT["LangGraph Agent Orchestrator"]
    AGT -- retrieve --> RAG
    RAG --> AGT
    API --> GAPI[("Google APIs: Gmail/People")] & TOK
    AGT --> PII
    API -. optional tasks .-> CEL[("Celery Workers — only if needed")]
    CEL -. for heavy jobs .-> VDB
    CEL -. sync/embedding .-> GAPI

```



LLM으로 메일 작성할 때 할 때 민감한 개인정보는 마스킹하여 입력할 필요가 있음.

소원) 코파일럿과 코드 래빗 중 어느 것이 괜찮을까요?

준호) 둘 다 괜찮지 않을까요?

상우) 🐇

소원) 깃헙 커밋 메시지 규칙 - 접두사로 feat, fix, refactor 등 컨벤션을 따르고 레포가 서버, 프론드 통합되어있으니 커밋 메시지에 server, android(또는 frontend) 적으면 어떨까요?

모두) 좋아요

소원) 깃헙 브랜치 전략

main은 배포용, develop를 통해서만 merge하고 Task별로 develop 브랜치에서 파생하여 브랜치 생성

브랜치 이름 접두사에 feature, fix, refactor 등, 접미사에 schedule sheet에서 정의한 Task ID 붙이기

```mermaid
gitGraph
    commit id: "main 초기"
    branch develop
    commit id: "develop 초기"

    branch feature/auth-login
    commit id: "feat: auth login"
    commit id: "feat: auth login UI"
    checkout develop
    merge feature/auth-login id: "merge P1"

    branch fix/profile-crash
    commit id: "fix: profile crash"
    checkout develop
    merge fix/profile-crash id: "merge P2"

    checkout main
    merge develop id: "release v1.0.0"

    branch hotfix/rate-limit
    commit id: "hotfix: rate limit"
    checkout main
    merge hotfix/rate-limit id: "release hotfix v1.0.1"
    checkout develop
    merge hotfix/rate-limit id: "sync hotfix"

```

상우) Git 공부해야겠다.

재완, 준호) 안드로이드 사용할 라이브러리 조사할게요.

상우, 수연) 영상 컷 편집 할 수 있어요.(데모 영상을 위한)

상우) UI 구상 열심히 해볼게요.

수연, 소원) 백엔드 가상환경 설정 

<html>
<body>
<!--StartFragment--><h3>데일리 스크럼 일정 (비대면)</h3>

요일 | 시간
-- | --
월요일 | 오후 10시 10분
화요일 | 오후 09시
수요일 | 오후 09시
목요일 | 오후 06시 50분
금요일 | 오후 10시


<p>주 1회는 정기 회의</p>
<!-- notionvc: 0e7bb79b-212b-432a-8b7b-bc8421123e90 --><!--EndFragment-->
</body>
</html>


# 2025-09-23(21:00 - 21:30)

## 🧑‍💻김소원(PM)

✅Today:

백엔드 가상환경 설정, 장고 프로젝트 생성, PR

🛠️Tomorrow:

도커 설정, 코드 래빗 설정

내일 회의 대비 각자 구현할 기능 우선사항 정리하기

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

안드로이드 자료 조사

🛠️Tomorrow:

안드로이드 스터디

내일 회의 대비 각자 구현할 기능 우선사항 정리하기

⚠️Blockers: 수업이 많아 시간이 부족

## 🧑‍💻박재완

✅Today:

안드로이드 자료 조사

🛠️Tomorrow:

안드로이드 스터디

내일 회의 대비 각자 구현할 기능 우선사항 정리하기

⚠️Blockers: UI 구현 방식(XML vs Jetpack Compose) 고민

## 🧑‍💻우수연

✅Today:

장고 스터디 자료 조사 및 선정

🛠️Tomorrow:

장고 스터디

내일 회의 대비 각자 구현할 기능 우선사항 정리하기

⚠️Blockers:

## 🧑‍💻이상우

✅Today:

UI 디자인 초안 작성

Figma : https://www.figma.com/design/5yfdCJzzoLOEnCwpYO2jnn/Xend?node-id=0-1&p=f

🛠️Tomorrow:

앱 플로우 및 UI 디자인 구상

내일 회의 대비 각자 구현할 기능 우선사항 정리하기

⚠️Blockers:

## 회의 내용 요약

수연) 프로젝트 요구사항 및 구현할 기능을 가능한 빨리 구체화해야 한다.

모두) 동의

## 다음 일정

내일 오후 8시 30분에 회의를 통해 Requirements & Specifications 정리

회의 전까지 구현할 기능 우선순위 정리 해오기



# 2025-09-24(20:30 - 23:00)

## 🧑‍💻김소원(PM)

✅Today:

코드 래빗 설정, 도커 설정

🛠️Tomorrow:

요구사항, 기능 정리

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

안드로이드 스터디

🛠️Tomorrow:

안드로이드 스터디(Jetpack Compose), UI 고민

⚠️Blockers: 

## 🧑‍💻박재완

✅Today:

안드로이드 스터디, 피그마에서 안드로이드 UI로 변환하는 툴

🛠️Tomorrow:

안드로이드 스터디, UI 고민

⚠️Blockers: 

## 🧑‍💻우수연

✅Today:

기능 우선순위 정리

🛠️Tomorrow:

장고 스터디

⚠️Blockers:

## 🧑‍💻이상우

✅Today:

UI 디자인 보완

🛠️Tomorrow:

스터디 및 오늘 정리한 내용 바탕으로 UI 보완

⚠️Blockers:

## 회의 내용 요약

프로젝트에서 구현할 주요 기능

### 주요 기능 정리

1. 관계 별 말투(톤) 설정 시(메일 작성 시) 선택한 말투 기준으로 메일 내용을 재구성하냐? 관계 기준으로 재구성하냐?
    1. LLM으로 메일 생성 시 입력하는 프롬프트에 잘 조합하여 적용하면 된다. (말투, 관계 둘 다 적용)
    2. 예시) 관계 + 사용자가 선택한 말투(톤) + 메일 내용 을 조합하여 프롬프팅
2. 메일 작성 전, 중 템플릿(메일 양식) 추천
    1. 의견) 메일 작성 전 아무 정보 없이 적절한 템플릿을 추천할 수 있을까?
    2. 의견) 메일 작성 중에는 템플릿 추천보다는 실시간 추천으로 메일 작성하는 게 더 유용할 것 같다.
    3. 결론) 템플릿은 메일 작성 전(시작)에 제공하며 사용자가 설정한 ‘자주 쓰는 메일 양식’의 개념으로 사용자가 저장해서 사용할 수 있게 구현한다.
3. 실시간 메일 텍스트 추천(텍스트 조각, 코파일럿 같은)과 AI를 이용한 메일 생성(사용자가 입력한 초안 기반)이 둘 다 필요한가? 둘 다 구현한다면 UI를 나눠야 할까?
    1. 의견) AI 메일 생성이 주된 기능이고 실시간 텍스트 추천 기능을 보조로 쓰면 좋을 것 같다.
    2. 의견) UI를 나눌 필요없이 메일 작성 UI에서 사용자가 입력하면 실시간 추천을 하고 입력을 멈추고 ‘생성’ 버튼을 누르면 AI 메일 생성을 실행한다.
    3. 결론) 하나의 메일 작성 UI에서 실시간 텍스트 추천과 AI 메일 생성 기능 둘 다 제공
4. 첨부파일 내용 기반 AI 메일 내용 추천이 필요한가? 필요하다는 발신 메일의 첨부파일과 수신받은 메일의 첨부파일 둘 다에 대해서 필요한가?
    1. 의견) 둘 다 있으면 좋을 것 같다.
    2. 결론) 수신, 발신 첨부파일 내용을 메일 생성, 실시간 추천 등에 반영
5. 피드백을 통한 메일 생성 프롬프트 업데이트를 어떻게 구현할 수 있을까?
    1. 의견) AI가 추천한 내용 중 User가 Accept한 메일을 그룹 단위로 저장하고 메일 작성 시 같은 그룹에 대한 메일을 프롬프트의 예시로 끼워넣는다.
    2. 의견) 파인튜닝은 제한적, retrieval 기반 In-context personalization이 더 적절해보임.
    3. 의견) 같은 그룹의 Accept한 메일 중 현재 작성하는 메일과 유사한 메일을 RAG 기법으로 활용하면 좋을 것 같다.
    4. 결론) 우선 그룹 단위로 유저가 최종 생성한 메일을 저장, 메일 작성 시 프롬프트에 적절히 활용하는 방식으로 구현. 작성 중인 메일의 수신자와의 메일이 최우선, 같은 그룹의 메일은 후순위.
6. 연락처(수신자)를 그룹으로 관리할 때 그룹은 어떤 기준으로 나눠야 하나? 조직 등 실제관계 기준? 사용자와의 친밀도 등  말투 톤 기준?
    1. 의견) 조직별로 나누면 조직마다 메일 작성 규칙이나 양식을 적용할 수 있다.
    2. 의견) 친밀도 혹은 수신자에게 어떤 톤으로 메일을 작성할 지에 따라 그룹을 묶는 게 낫지 않을까?
    3. 의견) 수신자에게 보낼 메일의 톤에 따라 그룹을 묶는다면 관계를 설정하는 것과 어떤 차이가 있나?
    4. 결론) 그룹은 구성하는 것은 사용자의 몫으로 남기고 그룹별 메일 작성 규칙, 양식, 프롬프트 등을 설정할 수 있게 한다.
7. 메일 답장을 보내는 경우, 수신받은 메일 기반으로 예상 답장을 생성해주면 좋을 것 같다.
    1. 의견) 사용자의 의견 없이 답장을 구성하는 것은 무리이지 않을까?
    2. 의견) 긍정, 부정 등 여러 옵션으로 메일 답장 후보를 제공하면 좋을 것 같다.
    3. 의견) 답장 작성 시에는 옵션을 제공하고 만약 사용자가 옵션을 선택하지 않을 시(마음에 드는 옵션이 없는 경우) 일반적인 메일 작성과 같은 Flow로 진행하면 될 것 같다.
    4. 결론) 답장의 경우에는 수신받은 메일 내용을 기반으로 답장 후보를 제공한다.
8.  AI로 메일 내용을 전부 생성하고 싶은 경우 앱에서 메일에 대한 필수 정보(목적 등)를 사용자에게 요구해야 할까?
    1. 의견) 필수 정보를 묻고 답하는 것과 메일 초안을 작성하는 것이 사용자 경험 면에서 크게 다르지 않다.
    2. 결론) 답장이 아닌 일반적인 메일 작성 시에는 적은 내용이라도 초안을 입력받는다. 
9. AI가 생성한 메일 내용이 마음에 들지 않는 경우, 예를 들어 특정 부분 삭제, 수정, 추가를 원할 경우 어떻게 사용자 입력을 받을 것인가?
    1. 의견) AI가 생성한 내용을 UI 상으로 편집할 수 있게 하고 그걸 바탕으로 재성성하면 된다.
    2. 결론) 메일 작성 UI에서 AI 생성 시 생성된 텍스트가 편집창에 적용되고 사용자는 자유롭게 수정할 수 있으며 그걸 바탕으로 재생성할 수도 있게 구현한다.
10. 메일 작성 에이전트가 꼭 필요할까?
    1. 의견) 다른 에이전트 서비스와의 차별성을 갖기 힘들 것 같다.
    2. 의견) 있으면 좋을 것 같지만 필수적인 기능은 아닐 것 같다.
    3. 결론) 에이전트는 보류

# 2025-09-25(18:40 - 19:00)

## 🧑‍💻김소원(PM)

✅Today:

도커 PR

서버 구조 설계 구상

```mermaid
---
config:
  layout: elk
---
flowchart LR
 subgraph APP["Android App (MVVM)"]
        UI["Compose Screen"]
        AVM["ViewModel"]
        AREPO["Repository (Retrofit)"]
  end
 subgraph API["Django REST API"]
        AUTH["OAuth2 Login (Google)"]
        MAIL["Mail API (Draft/Reply/Snippets)"]
        FILE["Attachment API (Proxy Download)"]
        EVT["Webhook Endpoint (Gmail Push)"]
  end
 subgraph DATA["Datastores"]
        PG["PostgreSQL (SoT)"]
        RED["Redis (Celery Broker, Cache)"]
        TMPFS["Ephemeral Storage (Temp Files)"]
  end
 subgraph CORE["AI Core (LangGraph)"]
        ORCH["Agent Orchestrator"]
        PGEN["Prompt Builder"]
        RRT["Retriever"]
        GEN["LLM Generate / Stream"]
        EDIT["LLM Edit/Rewrite"]
  end
 subgraph RET["Retrieval Layer"]
        VDB["Vector Store (pgvector → Milvus)"]
  end
 subgraph EXT["External APIs"]
        GAPI["Gmail/People API"]
  end
 subgraph BG["Background Workers"]
        CEL["Celery Worker"]
        TASKS["Jobs: Embedding, Parsing, Sync"]
  end
    APP -- Retrofit --> API
    API -- ORM --> PG
    API -- Enqueue --> RED
    API --> CORE
    CORE --> RRT
    RRT <--> VDB
    CEL --- TASKS
    CEL --> PG & RED & TMPFS & VDB & GAPI
    EXT -. Push .-> EVT
    EVT -- Validate & Enqueue --> RED

```

기능 정리

🛠️Tomorrow:

서버 구조 설계, 앱 구조 설계 등 각종 문서 정리

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

안드로이드 스터디, 프론트 플로우

🛠️Tomorrow:

안드로이드 스터디(Jetpack Compose), 로그인 구현 + 가능하면 메일 조회까지?

⚠️Blockers: 

## 🧑‍💻박재완

✅Today:

안드로이드 스터디

🛠️Tomorrow:

안드로이드 스터디, 구글 로그인 프론트엔드 파트 연구, 안드로이드 프로젝트 생성

⚠️Blockers: 

## 🧑‍💻우수연

✅Today:

장고 스터디, 도커 컨테이너 빌드 확인

🛠️Tomorrow:

장고 스터디, 서버 구조도 및 UI 초안 확인, 구글 로그인 구현 방법 스터디

⚠️Blockers:

## 🧑‍💻이상우

✅Today:

앱 플로우 초안 완성

🛠️Tomorrow:

안드로이드 & 장고 스터디, 구글 로그인 API 

⚠️Blockers:



# 2025-09-26(22:00 - 23:15)

## 🧑‍💻김소원(PM)

✅Today:

**Requirements & Specifications** 문서 작성 (User story, user acceptance criteria, Competitive Landscape 등)

서버 구조 구상

🛠️Tomorrow:

문서 작성

구조 설계

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

구글 로그인 구현 중

🛠️Tomorrow:

안드로이드 스터디, 구글 로그인 구현

⚠️Blockers: 구글 로그인 구현 중 이슈, 월요일에 전공 쪽지 시험이 있음.

## 🧑‍💻박재완

✅Today: 안드로이드 프로젝트 생성 PR, UI 디자인 검토

🛠️Tomorrow:

앱 플로우, 안드로이드 구조 설계(다이어그램), 지메일 메일 전송 API 연동

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: UI 디자인 검토, 장고 스터디, 서버 구조 구상

🛠️Tomorrow:

장고 스터디, 서버 구조 설계, 랭체인 스터디

ER 다이어그램 초안

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 장고 스터디, 구글 로그인 구현 방법 조사

🛠️Tomorrow:

문서 작성 보조, UI 디자인 수정(키보드 있는 버전 추가), 피그마→안드로이드 변환 툴 조사

⚠️Blockers:

## 회의 내용 요약

1. 연락처(그룹) 관련 데이터 저장 방식 (서버 DB or 앱 로컬 DB)
    
    로컬 DB에만 저장하면 여러 기기 간 동기화, 서버 내에서 처리 중 발생할 수 있는 문제가 여럿 존재
    
    서버 DB에만 저장하면 사용자 입장에서 인터넷 연결이 안되어 있으면 연락처 조회, 수정이 안됨.
    
    →서버 DB에 Source of Truth 로 저장하고 로컬 DB에 캐시처럼 저장, 인터넷 연결 시 동기화하는 방향으로 구현 (오프라인 상태에서도 연락처 관리할 수 있게)
    
2. 앱 UI/UX에 대한 토의

https://www.figma.com/design/5yfdCJzzoLOEnCwpYO2jnn/Xend?node-id=0-1&t=Tb9g19cZCyGPqCi2-1

사용자 경험 면에서 어떤 디자인이 좋을지에 대한 논의


# 2025-09-27(22:00 - 22:10)

## 🧑‍💻김소원(PM)

✅Today:

문서 작성

깃헙 액션 코드 린터 설정 및 pre-commit 설정

🛠️Tomorrow:

구조 설계 및 문서 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

안드로이드 스터디

🛠️Tomorrow:

다이어그램 보완

⚠️Blockers: 구글 로그인 구현 중 이슈 발생

## 🧑‍💻박재완

✅Today: 

안드로이드 라이브러리 조사/결정, 앱 플로우 다이어그램 보완

🛠️Tomorrow:

안드로이드 추가 스터디 및 구현(메일 전송 API 관련)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

장고 스터디 마무리

🛠️Tomorrow:

DB 스키마 구상

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

UI 디자인 수정

🛠️Tomorrow:

UI 디자인 수정, 피그마→안드로이드 변환 툴 조사

⚠️Blockers:


# 2025-09-28(22:00 - 22:10)

## 🧑‍💻김소원(PM)

✅Today:

Requirements & Specifications(Use Case, Non-functional Requirements 등) 작성

Design Documents 초안 작성

🛠️Tomorrow:

Design Documents 작성, API 명세 작성, DB 모델 스키마 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

안드로이드 다이어그램 수정

🛠️Tomorrow:

로그인 후 기본 정보 불러오기

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

안드로이드 추가 스터디

🛠️Tomorrow:

메일함/메일 작성 UI 구현

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

장고 스터디

🛠️Tomorrow:

구글 로그인 기능 구현 시작

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

피그마 to 코드 변환 툴 조사

🛠️Tomorrow:

UI 보완

⚠️Blockers:

## 회의 내용 요약

iteration 중간 점검 및 이번 주에 해야 할 일 정리 (파트별)

이번주 태스크 정리

### 디자인

- 앱 로고 제작 (primary color 반영)
- 피그마 UI 피드백 반영 (댓글 참고)
- 데모에 필요한 화면 우선 완성:
    - 로그인
    - 메일함(조회)
    - 메일 작성

### 프론트엔드

- 피그마 기반 로그인, 메일함, 메일 작성(초안) UI 구현
- 서버 API 완성 전까지 더미 데이터로 버튼/화면 동작 확인
- 서버 API 완성 후 연동 준비
- 메일 조회 무한 스크롤 관련 자료 조사
- (참고) API 명세는 PM이 이번 주 안으로 작성 예정

### 백엔드

- Django 모델(DB) 설계 및 구현
- 로그인, 메일 조회, 메일 작성 API 구현
- 랭체인 기반 LLM 체인으로 메일 작성 기능 구현
- 서버 EC2 배포 진행


# 2025-09-29(22:10 - 23:40)

## 🧑‍💻김소원(PM)

✅Today:

Design Documents 작성(ER 다이어그램, 클래스 다이어그램, API 명세 등)

🛠️Tomorrow:

서버 배포(EC2, RDS)

시간 되면 github action 자동 배포

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

firebase 가 아닌 서버를 통한 로그인 다시 구현(백엔드랑 기초 통신 사양)

🛠️Tomorrow:

로그인 토큰 처리 방법 고려

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

로그인, 메일 전송, 메일함 무한 스크롤

🛠️Tomorrow:

메일함, 메일 전송 UI

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

로그인 구현

🛠️Tomorrow:

로그인 구현 마무리

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

피그마 변환 툴 조사, UI 디자인 수정

🛠️Tomorrow:

앱 로고 만들기, 메일 조회 API 조사

⚠️Blockers:

## 회의 내용 요약

요구사항, ER 다이어그램, 클래스 다이어그램, API 명세 등 프로젝트 전반적인 설계에 대한 토의

UI 디자인 피드백

# 2025-09-30(21:00 - 21:50)

## 🧑‍💻김소원(PM)

✅Today:

서버 배포(EC2, RDS)

github action 자동 배포

🛠️Tomorrow:

랭체인 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

🛠️Tomorrow:

서버와 기본 통신 구현

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

메일함 UI 구현

🛠️Tomorrow:

무한스크롤, 메일 작성 UI

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

로그인 PR

🛠️Tomorrow:

로그인 PR 수정

⚠️Blockers: 구글 로그인 구현 방식에 대한 고민(안드로이드에 맞는 API 구현)

## 🧑‍💻이상우

✅Today: 

앱 로고, 메일 조회 API 조사

🛠️Tomorrow:

메일 조회 API (커서 기반 페이지네이션)

⚠️Blockers:

## 회의 내용 요약

앱 로고 선정 및 구글 로그인 PR에 대한 리뷰


# 2025-10-01(21:00 - 21:45)

## 🧑‍💻김소원(PM)

✅Today:

랭체인 사용하여 메일 생성 API 구현

🛠️Tomorrow:

메일 생성 API PR

문서 작성에 집중!

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

로그인 재구현

🛠️Tomorrow: 

api 추가연결/ 화면 연결

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

메일 작성 UI

🛠️Tomorrow:

메일 작성 UI 완성

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

로그인 API PR 리뷰 반영

🛠️Tomorrow:

메일 조회 API 구현

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 

UI 최종 검토

메일 조회 API 구현 중

🛠️Tomorrow:

메일 조회 API 구현, 메일 전송 API 조사

⚠️Blockers:

## 회의 내용 요약

로그인 구현 중

메일 조회 커서 기반 페이지네이션 - 무한 스크롤 연동

메일 작성

메일 전송 - API 호출만

메일 생성 - 스트리밍 화면 출력 구현

# 2025-10-02(18:50 - 19:00)

## 🧑‍💻김소원(PM)

✅Today:

랭체인 기반 ai 메일 생성 API 구현 및 PR

문서작성

🛠️Tomorrow:

문서 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today:

로그인 연동/ 전송기능 구현

🛠️Tomorrow:

페이지 연결

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻우수연

✅Today:

로그인 관련해서 Db 저장할때 이슈 fix 중

🛠️Tomorrow:

로그인 이슈 해결 및 pr 리뷰, 프론트와 연결

⚠️Blockers:

## 🧑‍💻이상우

✅Today:

메일 조회, 전송 API

🛠️Tomorrow:

 지금까지 구현한 api 가이드라인 작성 및 안드로이드 협업

⚠️Blockers:

# 2025-10-03(15:00 - 15:45)

## 🧑‍💻김소원(PM)

✅Today:

문서 작성

🛠️Tomorrow:

문서 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

🛠️Tomorrow: 

코드 보완

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

메일 생성 구현 중

🛠️Tomorrow:

메일 생성, 전송 구현

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

로그인 DB 관련 이슈 해결

🛠️Tomorrow:

API 명세 수정 및 코드 리뷰

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 

메일 조회, 전송 API 수정

🛠️Tomorrow:

메일 전송 API 연결

⚠️Blockers:

## 회의 내용 요약

1. 화면 이동
    1. 1시간
2. 메일 조회 API
3. 메일 생성
    1. 2시간
4. 메일 전송

내일 9시 비대면

1. 회고
2. 주요 기능
3. 스케쥴 시트 작성

# 2025-10-04(21:00 - 22:30)

## 🧑‍💻김소원(PM)

✅Today:

문서 작성

🛠️Tomorrow:

문서 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

🛠️Tomorrow: 

환경변수 처리

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

🛠️Tomorrow:

메일 생성 PR 

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

API 명세 수정

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow:

영상 제작(편집)

⚠️Blockers:

## 회의 내용 요약

다음 iteration 때 안드로이드 MVVM 구조로 리팩토링하기

iteration 2 스케쥴 시트 작성

# 2025-10-05(21:00 - 22:30)

## 🧑‍💻김소원(PM)

✅Today:

문서 작성(Design Documents, README.md 등)

🛠️Tomorrow:

API 문서 자동화

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

🛠️Tomorrow: 
안드로이드 메일 조회 API 연동
⚠️Blockers:

## 🧑‍💻박재완

✅Today: 
메일 생성 PR 

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 
영상 제작 및 최종 코드 수정

🛠️Tomorrow:
안드로이드 구조 공부 및 바꾸기

⚠️Blockers:

# 2025-10-10(19:30 - 21:00)
요약: 프론트엔드 코드 리팩토링, 연락처 API 개발

## 🧑‍💻김소원

✅Today: 메일 API 리팩토링

🛠️Tomorrow:

API 문서 관련 PR
DB 스키마 수정

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 메일 불러오기 연동

🛠️Tomorrow: 

⚠️Blockers: 연동중 오류 발생

## 🧑‍💻박재완

✅Today: 

🛠️Tomorrow:

⚠️Blockers: 연락처 UI 구현

## 🧑‍💻우수연

✅Today: 로컬 LLM 조사

🛠️Tomorrow: 프롬프트 구상

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow: 코드 리팩토링 및 피그마 그룹 옵션 추천 기능 디자인

⚠️Blockers:

# 2025-10-11(22:00 - 22:30)

## 🧑‍💻김소원

✅Today: 

🛠️Tomorrow:API 문서 PR

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today:

🛠️Tomorrow: 문서 정리

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 메일 프롬프트 구상

🛠️Tomorrow: 백엔드 API 정리

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 코드 리팩토링 PR

🛠️Tomorrow: 피그마 그룹 옵션 추천 기능 디자인

⚠️Blockers:

# 2025-10-12(22:00 - 22:30)

## 🧑‍💻김소원

✅Today: DB스키마 수정

🛠️Tomorrow: 문서 자동화 PR

⚠️Blockers: 시험

## 🧑‍💻맹준호(PM)

✅Today: 문서 정리, 코드 리팩토링

🛠️Tomorrow: 메일함 구현

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 주소록 UI

🛠️Tomorrow: 주소록 ViewModel설계

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 백엔드 API정리

🛠️Tomorrow: 백엔드 추가 구현

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 코드 리팩토링 수정

🛠️Tomorrow: 피그마 디자인

⚠️Blockers:

# 2025-10-13(22:00 - 22:30)

## 🧑‍💻김소원

✅Today: API문서 PR

🛠️Tomorrow: 도메인 등록

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 메일함 구현중

🛠️Tomorrow: 기능 연결

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 주소록 구현중

🛠️Tomorrow: 연락처 추가 구현

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 백엔드 분담

🛠️Tomorrow: api 리뷰

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 피그마 보완

🛠️Tomorrow: 피그마 UI 반영

⚠️Blockers:

# 2025-10-14(22:00 - 22:50)

## 🧑‍💻김소원

✅Today: 도메인 등록/ 로그인 오류 수정

🛠️Tomorrow: api 수정

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 로그인 오류 수정/ 메일함 기능 연결

🛠️Tomorrow: 문서 정리, 기능 연결

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 더미 기반 연락처 구현

🛠️Tomorrow: 연락처 추가 보완/ 서버 연동

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: api 리뷰

🛠️Tomorrow: 백엔드 테스트 코드 생성

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 피그마 UI 반영

🛠️Tomorrow: 메일 작성 디자인

⚠️Blockers:

# 2025-10-15(21:00 - 21:40)

## 🧑‍💻김소원

✅Today: api 수정, 로그인 오류 수정

🛠️Tomorrow: 개인정보 마스킹

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 문서 정리, 기능 연결

🛠️Tomorrow: 브랜치 병합

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: PR버그 수정, 애니메이션 수정

🛠️Tomorrow: 연락처 추가 api 연결

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: api 리뷰

🛠️Tomorrow: 백엔드 테스트 로직 구성

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 피그마 UI 구성

🛠️Tomorrow: UI 구성

⚠️Blockers:

# 2025-10-16(18:50 - 19:00)

## 🧑‍💻김소원

✅Today: 개인정보 마스킹

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 버그 수정, 브랜치 중복 병합

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 연락처 추가 api 연결

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 백엔드 테스트 로직 구성

🛠️Tomorrow: 

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: UI 구성중

🛠️Tomorrow: 

⚠️Blockers:

# 2025-10-17(22:00 - 22:30)

## 🧑‍💻김소원

✅Today: 개인정보 마스킹/ 답장 선택지

🛠️Tomorrow: 기능 완성

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 글씨 옵션

🛠️Tomorrow: 메일 저장/ 검색/ 모델 선택 구현

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 연락처 추가 통신, 코드 수정, 메일 생성 오류 수정

🛠️Tomorrow: 그룹 생성 기능 완료

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 실시간 연결 기능 구성

🛠️Tomorrow: 연결 기능 구현

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow: 로그인 창 디자인, 템플릿 처리

⚠️Blockers:

# 2025-10-18(22:00 - 22:30)

## 🧑‍💻김소원

✅Today: 답장 선택지 구현

🛠️Tomorrow: 구현 기능 보완

⚠️Blockers:

## 🧑‍💻맹준호(PM)

✅Today: 메일 저장/ 검색/ 오류 수정중

🛠️Tomorrow: 버그 수정, 2주기 마무리

⚠️Blockers: 

## 🧑‍💻박재완

✅Today: 그룹 생성 기능 완료, 메일 프롬프트 구현중

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 실시간 기능 구현중

🛠️Tomorrow: 

⚠️Blockers: 

## 🧑‍💻이상우

✅Today: 템플릿 처리

🛠️Tomorrow: 

⚠️Blockers:

# 2025-10-20(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

시험공부 ㅠㅠ

🛠️Tomorrow:

연락처 추가하는 api 수정

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

시험공부

🛠️Tomorrow: 

메일보관함에서 버그가 몇개 있는데, 아직 해결을 못해서 그거 고치고 추가로 답장 더 구현

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

iteration 2 기준 그룹 추가하면 바로 반영이 안되는 버그 해결 PR 

🛠️Tomorrow:

연락처 그룹 삭제 및 수정 기능

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

시험공부

🛠️Tomorrow:

실시간 추천 기능 구현

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 

시험 공부ㅠㅠ

🛠️Tomorrow:

답장 UI 조금 깔끔하게. 기존 UI 보완. 메일 상세 조회  디자인 

⚠️Blockers:

## 회의 내용 요약

다음주 중간 발표가 있으니 기존 기능 통합 중점 

백엔드: 메일 생성 api 연락처 추가 api 수정 그룹 프롬프트 옵션 수정 api , 실시간 추천, 답장 선택지 추천 기능

프론트엔드: 그룹 프롬프트 옵션, 답장 UI, 답장 선택지 api, *메일 **생성 연동, 연락처 삭제, 수정 기능, 그룹 - 연락처할당 x,

도메인 오류 → 에뮬레이터 문제 가능성 확인

# 2025-10-22(온라인)

김소원
  [10월 21일 오후 7:33](https://five-is.slack.com/archives/C09GFRZSW5C/p1761042827154599?thread_ts=1761042806.576659&cid=C09GFRZSW5C)
오늘 한 일 X
내일 할 일 이전 값과 같음


우수연
  [10월 21일 오후 7:49](https://five-is.slack.com/archives/C09GFRZSW5C/p1761043776261589?thread_ts=1761042806.576659&cid=C09GFRZSW5C)
오늘 한 일: X
내일 할 일: 내일은 정말 실시간추천기능 관련 구현을 조금이라도 해보려고 합니다.
내일 스크럼에서 목요일 ta meeting를 준비해야 할 것 같습니다.
 테스팅 도큐먼트 등을 발표해야 한다고 공지가 되어있네요 (편집됨) 


박재완
  [10월 21일 오후 9:42](https://five-is.slack.com/archives/C09GFRZSW5C/p1761050542674119?thread_ts=1761042806.576659&cid=C09GFRZSW5C)
오늘 한 일: 연락처/그룹 삭제 구현
내일 할 일: 그룹 프롬프트 옵션 관련 구현
(편집됨)


맹준호
  [10월 21일 오후 11:45](https://five-is.slack.com/archives/C09GFRZSW5C/p1761057946423739?thread_ts=1761042806.576659&cid=C09GFRZSW5C)
오늘 한 일 없음
내일 할 일 이전과 동일...


상우
  [10월 22일 오전 1:11](https://five-is.slack.com/archives/C09GFRZSW5C/p1761063081843969?thread_ts=1761042806.576659&cid=C09GFRZSW5C)
오늘 한 일 없음
내일 할 일 메일 상세 조회 ui 및 답장 ui 구현

# 2025-10-22(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

연락처/그룹 관련 수정 API PR 올림! 

🛠️Tomorrow:

답장 구현 이라고만 적어달라.

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

버그수정 + 동기화 문제 고민 중.

🛠️Tomorrow: 

테스팅 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

그룹 프롬프트 옵션(그룹 추가할 때 옵션 넣는거)

연락처 그룹 API 연동 작업 

🛠️Tomorrow:

테스팅

⚠️Blockers: 

매순간.. 어렵다

## 🧑‍💻우수연

✅Today: 

실시간 추천 구현 시작 하려고 프론트 백 연결하는 웹소켓 통신 서치 

디바운스? 이후 특정 시간(몇 백 밀리세컨드) 입력이 없을 시 gpu 요청하는 것. 

프론트에서도 관련된 코드 요청. 

🛠️Tomorrow:

실시간 추천 진짜 구현. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 

메일 상세조회 ui 피그마 다듬었고 답장 UI (옵션추천ver) + 답장 직접 작성 창

금요일 밤 소원님께서 답장추천 api 를 만들어주시면 토요일에 연동하고 답장은 마무리할 생각. 

 

🛠️Tomorrow:

답장 작성 기능 + UI 

⚠️Blockers:

메일 내용을 받을 때 web view 사용. html 그대로 받아옴

단점 : 어색하다? 

**괜찮은 라이브러리 하나 있을 수 있다.** 

webview: 브라우저 그대로 띄우는거라서 좀 별로다?

## 회의 내용 요약

**What you must do**:

- **Who**
    
    백: pair programming (장점: 전체 코드 이해도 높음. 단점: 개발 속도 느려짐, 머지되는데 오래걸림) 
    
    커밋 수 동등하게 해줘야하니까
    
    프론트: 재완 > 준호  
    
          준호 > 상우 
    
          상우 > 재완
    
- **When**
    - Define “when” tests will run (e.g., before merges after PM approval, or at every commit, etc.).
    
    PR 올린 직후  test   승인전 머지전   
    

백엔드 unit test : 각 api 별로 test code 각 상황에 대해서. 

결과 콘솔로 띄우면 되나요? coverage python 패키지. 

함수마다 test code가 있냐 없냐. 

테스트 방식 백엔드 서치

어려운 점: 앱 에서 다른 앱의 모델을 쓰는 경우, 다른 앱 모델을 쓰면 오류가 남. 참조가 안됨. 앱 별로도 같이하는 테스트. 

tdd : 개발속도 절반ㅜㅜ

각자 프론트, 백 테스트 하는 것을 기한을 언제까지 할까요?

지금까지 구현한 것 기준. unit test coverage를 다음주까지. 

iter3은 일단 기능 완성에 초점. 

안드로이드 백 통합 

1주정도.

# 2025-10-23(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

메일 생성 api 완성. 보낸 api. 메일 내용을 저장해서. 가져오는 걸로. 답장 api. 

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

웹소켓 api 

🛠️Tomorrow: 

테스팅 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

그룹 프롬프트 옵션(그룹 추가할 때 옵션 넣는거)

연락처 그룹 API 연동 작업 

🛠️Tomorrow:

테스팅

⚠️Blockers: 

매순간.. 어렵다

## 🧑‍💻우수연

✅Today: 

실시간 추천 구현 / 프론트에서 메일 창 입력하는

🛠️Tomorrow:

실시간 추천 진짜 구현. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 없음

🛠️Tomorrow:

답장 작성 기능 + UI 

⚠️Blockers:

메일 내용을 받을 때 web view 사용. html 그대로 받아옴

단점 : 어색하다? 

**괜찮은 라이브러리 하나 있을 수 있다.** 

webview: 브라우저 그대로 띄우는거라서 좀 별로다?

답장 스트리밍, 웹소켓 api. 프론트

## 회의 내용 요약

롬프트 엔지니어링 작업에 인력이 더 필요함.
문제 자체가 새롭고 재미있지만 말투를 뽑는 게 특히 어렵다.
이 부분만 잘 해결하면 지금 UI 수준을 유지해도 충분히 괜찮다.
다 같이 협업해도 좋을 것 같고, 연구실에서는 아직 해본 적 없지만 상원 조교님께 메일로라도 논의 가능하다.

실시간 구현은 Redis와 WebSocket을 이용해 프론트엔드, Django 서버, GPU 서버가 통신하는 구조로 되어 있다.
현재 파이프라인은 구축 완료 상태이며, 지연 시간은 약 500ms 정도로 설정되어 있다.
너무 빠르다고 느껴지면 조정할 계획이다.
다만 실시간 완성형 구현을 4일 안에 발표용으로 완성하기는 쉽지 않다.

프롬프트 엔지니어링은 말투, 관계, 그룹에 집중해야 하고, 차별화 포인트는 LLM을 통한 말투 분석이다.
직접 말투를 쓸 수는 없기 때문에, 보낸 메일을 기반으로 학습하는 구조이며 이미 그 구조는 완성되었다.
어떤 메일을 어떻게 넣을지 구체적으로 정리해야 한다.
보낸 메일이 없으면 같은 그룹 데이터를 활용하는 방식이다.

few-shot만으로는 한계가 있어서, 공적인 대화에서는 성능이 잘 나오지만 개인적 관계에서는 어려움이 있다.
스프레드시트로 테스트 케이스를 정리하고, 전체를 돌려보며 특정 관계에서 오작동하는 케이스를 찾아야 한다.
특히 교수님 → 동료 교수님 같은 애매한 관계에서는 정중도를 잘못 판단하는 경우가 있다.
이런 경우는 수동 프롬프트나 하드코딩된 보정이 필요하다.

Validator LLM을 만들어서 원래 말투와 생성된 말투를 비교하고 차이를 평가해 개선하는 방법도 검토 중이다.
지연 시간 문제는 존재한다.
최근에는 에이전트 구조를 사용하는 트렌드가 있으며, CoT나 few-shot 혼합 방식이 유용하다.

few-shot 세팅 시 어떤 데이터를 뽑을지가 핵심이고, 이를 자동화하는 로직이 필요하다.
관계와 컨텍스트에 따라 어투가 달라지기 때문에 경우의 수가 매우 많아진다.
메일을 임베딩해서 유사한 사례를 자동으로 가져오는 방식이 좋으며, 보낸 메일이 수백 개 이상일 때 성능 차이가 두드러진다.
데이터를 늘리는 것만으로도 프로젝트의 성과를 어필할 수 있다.

메일의 구조상 포워딩, CC 등 다양한 패턴이 있어서 시나리오가 복잡해질수록 처리할 기술적 요소도 많다.

# 025-10-24(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

제가 오늘 약속이 생겨서 아직 시작을 못했습니다... 

자기 전에 웹소켓 연결이랑 스트리밍 기초 구현 해서 올려두겠습니다. 

🛠️Tomorrow: 

테스팅 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

그룹 프롬프트 옵션 설정할 수 있게 작업. 

유저 프롬프트 옵션 추가할 수 있게 만들었고 / pr  

그룹이랑 연락처 수정하는 화면  

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

실시간 추천 기능 구현 > 내일 백엔드랑 gpu 서버 연동 테스트

🛠️Tomorrow:

실시간 추천 진짜 구현. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 

답장 전송까지했는데. 테스트를 하다가 메일전송하는데 html 이 text로 보내지는게 오류 발견했고요

답장 옵션추천 ui 랑 api 연동만 하면 

🛠️Tomorrow:

답장 작성 기능 + UI 

⚠️Blockers:

메일 내용을 받을 때 web view 사용. html 그대로 받아옴

단점 : 어색하다? 

**괜찮은 라이브러리 하나 있을 수 있다.** 

webview: 브라우저 그대로 띄우는거라서 좀 별로다?

논의사항 

메일 생성 구현

관계를 입력 ( 상대방과의 관계 + 본인의 역할) 

관계 설정할 때 직접 입력은 아니고 

업무 동료, 개인 관계, 대학 동기 선택지가 있음. 

노션 페이지 하나 만들어서 리스트업을 해야할 것

유저 - 상대방 

학생 -  교수 api 수정 해야함. 

많이쓰는 거 위주로 지정된 거. 

직접입력 칸에는 각각 넣는데, 선택지주는 칸에는 우리가 정해줘도 괜찮을 것 같은 개인적인 생각.

클라이언트에서 선택지 저장해줘도 괜찮을 듯. 

프롬프트 옵션 기본 값 생각

# 2025-10-25(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

메일 생성 api 완성. 보낸 api. 메일 내용을 저장해서. 가져오는 걸로. 답장 api. 

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

웹소켓 api 

🛠️Tomorrow: 

테스팅 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

그룹 프롬프트 옵션(그룹 추가할 때 옵션 넣는거)

연락처 그룹 API 연동 작업 

🛠️Tomorrow:

테스팅

⚠️Blockers: 

매순간.. 어렵다

## 🧑‍💻우수연

✅Today: 

실시간 추천 구현 / 프론트에서 메일 창 입력하는

🛠️Tomorrow:

실시간 추천 진짜 구현. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 발표 준비 
🛠️Tomorrow: 
답장 작성 기능 + UI 

⚠️Blockers: 

# 2025-10-26 (온라인)

## 🧑‍💻김소원

✅Today: 요구사항 정리 및 설계 문서 초안 작성
🛠️Tomorrow: 프롬프트 엔지니어링 구조 점검
⚠️Blockers: 없음

## 🧑‍💻맹준호

✅Today: 웹소켓 스트리밍 기본 테스트
🛠️Tomorrow: 서버 간 통신 안정화
⚠️Blockers: 연결 끊김 간헐적 발생

## 🧑‍💻박재완

✅Today: 그룹/유저 프롬프트 옵션 UI 점검
🛠️Tomorrow: API 연동 테스트
⚠️Blockers: 프론트 데이터 전달 형식 불확실

## 🧑‍💻우수연

✅Today: 실시간 추천 기능 백엔드 연동 테스트
🛠️Tomorrow: GPU 서버 연결 및 응답 시간 조정
⚠️Blockers: 응답 지연

## 🧑‍💻이상우 (PM)

✅Today: 전체 진행 상황 점검 및 테스트 계획 수립
🛠️Tomorrow: 답장 작성 + UI 연동 검수
⚠️Blockers: 없음

#2025-10-27 (온라인)

## 🧑‍💻김소원

✅Today: 프롬프트 구조 정리 및 tone 관련 실험
🛠️Tomorrow: tone·관계 기반 프롬프트 세분화
⚠️Blockers: 데이터 부족 (메일 샘플 수 제한)

## 🧑‍💻맹준호

✅Today: 실시간 스트리밍 개선 및 버퍼 조정
🛠️Tomorrow: 응답 지연 모니터링 로직 추가
⚠️Blockers: 비동기 처리 불안정

## 🧑‍💻박재완

✅Today: 그룹/유저 설정 페이지 UI 수정
🛠️Tomorrow: 백엔드 연결 및 상태 표시 개선
⚠️Blockers: API 응답 형식 변경 예정

## 🧑‍💻우수연

✅Today: GPU 서버 연동 완료, 초기 응답 테스트
🛠️Tomorrow: 추천 문장 정확도 검증
⚠️Blockers: 샘플 데이터 부족

## 🧑‍💻이상우 (PM)

✅Today: 기능별 진행 상황 점검, 발표 초안 구성
🛠️Tomorrow: 데모 시나리오 정리 및 검토 회의
⚠️Blockers: 일정 압박

# 2025-10-28 (온라인)

## 🧑‍💻김소원

✅Today: 프롬프트 세분화 완료, tone 예시 정리
🛠️Tomorrow: 문체 검증 로직 초안 작성
⚠️Blockers: 모델 응답 변동성

## 🧑‍💻맹준호

✅Today: 실시간 응답 지연 문제 해결
🛠️Tomorrow: 전송 안정성 테스트 및 로그 정리
⚠️Blockers: 일부 케이스에서 재연결 필요

## 🧑‍💻박재완

✅Today: 프롬프트 옵션 저장 기능 구현
🛠️Tomorrow: UI 마감 및 오류 처리 보완
⚠️Blockers: 병합 후 충돌 예상

## 🧑‍💻우수연

✅Today: 추천 기능 모델 개선 및 성능 테스트
🛠️Tomorrow: 결과 로그 분석 및 파라미터 튜닝
⚠️Blockers: GPU 서버 부하

## 🧑‍💻이상우 (PM)

✅Today: 전체 기능 통합 테스트 진행
🛠️Tomorrow: 발표 자료 최종 점검 및 리허설
⚠️Blockers: 일부 기능 시연 타이밍 조정 필요

# 2025-10-29(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

창통설 이슈  울고 싶어요 

🛠️Tomorrow:

메일 api 수정

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

메일 받는 처리. 고민 중

테스트는 몇 개 만들었음

🛠️Tomorrow: 

테스트 오전 중으로 올림. 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

db 스키마 완성. 

연락처 그룹 삭제 하는거 구현. 

그룹 + 연락처 : (연락처 상세에서 메일 작성창 넘어가게하기)

그룹 ui 프롬프팅 ui, 옵션 프롬프팅 기능 기본적인 것은 구현

그룹 상세 > 연락처 상세 x 

연락처 상세 > 그룹 상세 o   

🛠️Tomorrow:

db 구현 완성,  그룹 + 연락처 진행. 

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

낮까지 gpu 서버 접속 ㅠㅠ

배포가 되어야 백엔드 서버 통신 가능

pr 올림. 웹소켓 통신 때문에 파이썬 버전 낮추고 환경 재설정

웹소켓 테스트 할 수 있나요? 넵

🛠️Tomorrow:

테스트. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 

답장 api 연동 과 ui 완료했습니다. 

완료는 아니에요. 실시간으로 스트리밍 나오는게 잘 안돼서 지금 막힌상태이고, 로딩중 ~~ 짠. 하고 나오는 것 까지는 지금 구현이 되어있고. 스와이프도 잘 됩니다. 

답장을 메일로 받은 경우

RE: ~~~ 

원래 메시지를 주고 

안녕하세요 반갑습니다 .

&nslp

text/html 여기서 뭔가 문제가 있는것 같은데 한번나중에 시간나시면 확인.

감사합니다. 줄바꿈이 되는 것도있찌만 안되는 경우도 발생한다. 

🛠️Tomorrow:

발표자료 만들기(gpt로 쓰고있는 프롬프트(백)랑 결과)

- 준비 자료

퓨샷 넣어있나요? 랭 스미스에 안나와요?

  

⚠️Blockers:

## 회의 내용 요약

프론트에서는 메일을 html로 받아 ai가 처리한 뒤 텍스트로 출력하는 구조로 진행하기로 함. 리치텍스트 스트리밍 관련 문제가 있고, 메일 조회 시 시간을 기준으로 불러오는 기능은 추가 검토 필요. 연락처와 그룹 UI는 id를 기준으로 색상을 랜덤 배정하며, 이모티콘 사용도 아이디어로 논의됨.

백엔드에서는 프롬프트 확인 api 추가, ai 첨부파일 분석 기능 구현, 메일 생성과 답장 생성에 첨부파일 분석을 넣는 방향으로 결정됨. 메일 목록 및 상세 api는 html 관련 이슈로 수정 예정이며, 생성 및 답장 응답을 텍스트로 할지 html로 할지 결정해야 함.

테스트 항목으로는 api 및 유틸 함수 단위 테스트, 백엔드-gpu 통신 테스트, 프론트-백 통신 테스트가 포함됨.

구글 주소록 동기화 기능은 api를 통해 주소록을 불러오고, 각 항목을 선택하여 추가할 수 있도록 하며 이름과 이메일 입력 시 관계와 프롬프트 정보를 ai가 추천하는 방식으로 계획됨. 메일 주소를 기준으로 주고받은 메일을 구글 api로 받아 분석하는 로직은 약 3~4초 정도 소요될 것으로 예상됨.

사용자 테스트는 추후 진행 예정이며, 피드백 반영 여부는 선택적으로 할 계획임.

# 2025-10-30(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

메일 상세, 목록  조회 api : 특정 시점 이후  수정 중

🛠️Tomorrow:

api 수정, 프롬프트 알려주는 api 

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

테스트 pr 올림 

🛠️Tomorrow: 

통합 테스트 + 웹소켓 통신

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

db 동기화 문제. 

🛠️Tomorrow:

연락처 만들 때 관계 role 2개 정하는 것. 보완 

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

🛠️Tomorrow:

웹소켓 통신할 때 인증관련 문제. 

⚠️Blockers: 

## 🧑‍💻이상우(PM)

✅Today: 

🛠️Tomorrow:  

⚠️Blockers:

## 회의 내용 요약

프론트에서는 html로 메일을 받아 ai가 텍스트로 출력하는 구조로 확정. 리치텍스트 스트리밍 문제와 시간 기준으로 메일 조회하는 기능은 추가 검토 필요. 연락처·그룹 UI는 id 기반으로 랜덤 색상 배정, 이모티콘 사용 아이디어가 나옴.

백엔드는 프롬프트 확인 API, AI 첨부파일 분석 기능 추가 예정. 메일 생성 및 답장 생성 시 첨부파일 분석 포함. 메일 목록·상세 API는 html 처리 관련 수정 필요. 응답을 텍스트로 할지 html로 할지 결정해야 함. 테스트 항목은 API 유닛 테스트, 백–GPU, 프론트–백 연동 테스트.

구글 주소록 동기화 기능은 API로 불러와 개별 추가할 수 있게 하고, 이름·메일 입력 시 관계 및 프롬프트를 AI가 추천하도록 함. 관계 추천 시 토큰 비용이 큼. 사용자 테스트는 선택적으로 진행 예정.

피드백에서는 아이디어는 좋지만 차별화가 부족하다는 지적이 있었고, 해결 방향은 명확하나 단순한 감이 있다고 언급됨. few-shot 선정에 따른 성능 차이를 잘 정의해야 함. 관계와 그룹의 차이를 명확히 설명할 필요 있음(관계는 친밀도, 그룹은 역할 기반).

매트릭을 설정해 성능 평가를 명확히 제시하라는 의견이 있었으며, 다른 접근 시도도 검토하기로 함. 앱의 목적과 사용성은 긍정적으로 평가받음.

현재 프론트–백 통신(WebSocket–Redis)은 기본 연결은 되었으나 인증 관련 문제가 있음. GPU 관련 주요 기능이 아직 미비함.
UI는 전반적으로 무난하지만 완성도보다는 기능 구현 우선으로 결정.
남은 기능들을 리스트업해 우선순위를 정하고 정리하기로 함.

휴리스틱 평가 기준(criteria)은 존재하지만 채점은 하지 않으며, UI/UX보다는 기능 완성에 집중하기로 함.

추가 논의로, GPT 생성 여부를 구분할 수 있도록 워터마크를 넣는 아이디어가 있었고, 엑세스 토큰 헤더 처리 및 LG Exaone 모델이 가장 안정적이라는 평가가 나옴.
프롬프트 옵션은 기본 세트를 만들어두고, 친밀도 설정과 함께 세트별 선택 구조로 불러오는 방식으로 결정됨.

로컬 DB 구현 PR 진행 중.
연락처 탭이나 상세 정보 조회 시 로컬 DB에서 데이터를 표시하고, 동시에 서버와 동기화 요청을 보내 변동사항이 있으면 즉시 반영되도록 함.
로컬 DB의 장점은 네트워크 오류나 일시적 서버 문제로 인한 불안정성을 줄이는 것.
변동이 없을 때는 UI상에서 별다른 변화 없이 동작하도록 설계됨.

연락처 관계 설정은 두 가지 항목으로 제한하며, 직접 입력 방식만 유지하기로 함.
‘학생’, ‘업무 동료’, ‘교수님’ 등 자주 쓰는 관계만 기본으로 두고, 10개 이상 넘어가면 사용성이 떨어질 수 있어 제한을 검토 중.
메일 작성 시 등록된 연락처의 정보를 자동 반영하기 위해 로컬 DB 연동이 필요함.

준호는 실시간 추천 기능 일부 수정 및 클라이언트 측 DNS 관련 문제를 해결 중.
소원, 수연은 프롬프팅 개선 방향 논의.
사람 고유의 말투를 LLM에 반영하는 것이 가장 어려운 점으로 꼽힘.
앱의 핵심은 관계와 그룹에 맞춰 메일을 작성하는 것이며, few-shot 샘플 내에서 관계를 나타내는 문장을 포함하도록 설계하고 있음.
샘플 선정 시 유사도가 너무 높은 데이터는 피하고, 각 그룹이나 상대방에게 고유한 예시를 선택하는 방향으로 논의됨.
유사도 판단은 벡터 DB의 코사인 유사도를 기준으로 하며, 사람이 지정 가능한 그룹 수를 제한해 효율성을 높일 계획.

말투를 어떻게 추출할 것인지가 핵심 과제로, 구체적인 방법은 각자 탐색해보기로 함.
few-shot 선정 로직이 프롬프트 성능 향상에 가장 직접적인 개선 포인트로 판단됨.

다음 회의는 토요일 오전 9시에 진행 예정이며, few-shot 선정 로직 및 프롬프팅 구조 아이디어를 공유하는 시간으로 계획됨.
이후 이터레이션3 데모 영상 촬영과 정보 공유, 이어서 이터레이션4 계획(스케줄 및 태스크 구상)을 위한 짧은 브레인스토밍을 진행하기로 함.
통합 테스트도 병행 예정.


# 2025-11-1(21:00 - 22:30)

## 🧑‍💻김소원

✅Today:

메일 목록 api 수정 (속도 개선) 

특정 시점 이후에 불러오는 것도

테스트 코드 작성 : 커버리지 88% 도달!!

첨부파일 ai 분석 api 기능. 

🛠️Tomorrow:

서버 celery 설정

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

테스트 코드를 좀 더 넣었고, 통합테스트 작성하고 있습니다. 아까 실시간 추천 위치 바꾸는걸 했는데 린트 통과가 뭔가 안되어서 커밋은 못했습니다. 수정하고 올리겠습니다..

🛠️Tomorrow: 

통합 테스트, 린터 이슈 해결

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

연락처 추가 관계 ui 수정.

메일에서 연락처 등록되어있으면 표시되게 하는 기능 진행 중 

🛠️Tomorrow:

연락처/그룹 추가 UI

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

실시간 추천 pr  

모델 생성하는 게 출력 문제가 있음

바로 프론트에서 쓸 수 있는 형태도 아님.

형식 고정 출력

답장 아니고 다음 이어서 쓰도록 프롬프팅 수정

속도도 괜찮음.

🛠️Tomorrow:

데모 영상 촬영 지원 및 피드백

⚠️Blockers:

## 🧑‍💻이상우(PM)

✅Today: 

목록 조회 하는 거 api 수정에 맞춰서 프론트엔드 코드도 수정

실시간 추천 프론트엔드에서 연동 작업

gpu 서버를 켜야함. 

명령어. 

데모 영상. 

🛠️Tomorrow:  

iteration3 데모 영상 촬영 

⚠️Blockers:

## 회의 내용 요약

로직 및 기능 중심의 논의가 이루어짐.

### **1. Few-shot 메일 선정 로직**

- 메일 전체가 아닌 **말투가 드러나는 문장만** few-shot에 포함시키는 방향으로 논의됨.
- 그룹 A의 B에게 메일을 보낼 경우,
    1. 그룹 A와 다른 그룹 간의 유사도를 계산해 **가장 유사도가 낮은 메일** 몇 개를 우선 선정,
    2. 그중에서 그룹 A 내부 메일들끼리 다시 비교하여 **가장 유사도가 낮은 문장**을 뽑아 최종 few-shot으로 사용.
- 핵심 아이디어는 **유사도가 낮은 문장이 해당 관계의 고유한 말투를 잘 반영한다**는 점.
- 복잡도와 비용이 커질 수 있으므로, 실시간 추천이 아닌 **메일 생성 단계에만 적용**하는 방안 제시.

---

### **2. 메일 말투 분석 및 저장 구조**

- 메일을 보낼 때마다 **각 메일 단위로 말투 분석** 수행.
- 분석 결과를 **개인(contact)**과 **그룹(group)** 단위 큐에 각각 저장.
- 새로운 메일이 들어올 때마다 최근 N개의 분석 결과를 활용해 **종합적인 톤 분석 업데이트**.
- 비용 절감을 위해 **주기적(예: 5시간마다)**으로 배치 분석하는 방안 검토.
- 분석 결과는 **few-shot 프롬프트에 활용 가능**하며, 메일 전문이 아닌 “특징 문장”만 추출해도 가능하다는 의견.

---

### **3. 관계·그룹 프롬프팅 구조**

- 관계와 그룹을 각각 다른 축으로 프롬프트에 반영하되,
    - 관계 → 말투, 친밀도 중심
    - 그룹 → 내용 구조나 업무 문맥 중심
- few-shot도 **관계 기반 문장 하나 + 내용 기반 문장 하나**로 나누어 적용하면 효과적일 것으로 예상.

---

### **4. Cold Start 및 학습 문제**

- 사용자에게 보낸 메일 이력이 없는 경우를 대비해
    - **수동 분석 버튼** 제공 제안.
    - **보낸 이력 없음 표시**로 사용자에게 알림.
- 잘못된 말투가 학습되는 부작용 가능성 지적 → **앱의 목적(적절하고 공적인 어투 유지)**을 기준으로 필터링 필요.

---

### **5. 테스트 및 일정**

- **백엔드:**
    - 유닛 테스트 목표 80%
    - 실시간 테스트 항목: context prompt, 첨부파일 분석, 프롬프팅 구조
    - 프롬프트 내용은 목요일 전까지 완성 예정
- **프론트엔드:**
    - 기본 유닛 테스트 완료 (약 80%)
    - 통합 테스트 진행 중 (약 20%)
    - 기능: 프롬프트 표시 UI, 연락처/그룹 생성, 디자인 언어 통일, XML 기반 스트리밍 구조
    - 후순위 작업: 답장 옵션 추천

---

### **6. 추가 개발 항목**

- 메일함에서 **연락처 추가 기능**
- **보낸 메일 조회함** 구현
- **APK 빌드 및 아이콘 설정**
- **그룹별 이모티콘** 설정
- **AI 분석 UI 구성**

---

### **7. 기타**

- 사용자 말투 학습 시 잘못된 어투 반영 가능성에 대한 우려 제기 → 안전 장치 논의 필요.
- 앱의 방향성과 목적(공적인 이메일 작성 지원)을 다시 명확히 인식하기로 함.
- 통합 테스트 및 **이터레이션3 데모 영상 제작**, 이어서 **이터레이션4 계획 수립**(스케줄 및 태스크 브레인스토밍 예정)

# 2025-11-02(온라인)

## 🧑‍💻김소원

✅Today:

서버 celery 설정

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

통합 테스트, 린터 이슈 해결

🛠️Tomorrow: 

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

연락처/그룹 추가 UI

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

데모 영상 촬영 지원 및 피드백

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻이상우(PM)

✅Today: 

iteration3 데모 영상 촬영

🛠️Tomorrow:  

⚠️Blockers:

# 2025-11-03(21:00 - 21:50)

## 🧑‍💻김소원

✅Today:

celery 설정

🛠️Tomorrow:

ec2 이슈 해결(t3.micro 메모리 이슈)

휴리스틱 대비 메일 데이터

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

보낸 메일함 구현

안드로이드 테스트 보완

🛠️Tomorrow: 

보낸 메일함 UI 수정

휴리스틱 대비 메일 데이터

⚠️Blockers:

예비군

## 🧑‍💻박재완(PM)

✅Today: 

앱 런처 아이콘 설정

테스트 코드 리뷰

🛠️Tomorrow:

휴리스틱 대비 메일 데이터

⚠️Blockers: 

예비군

## 🧑‍💻우수연

✅Today: 

말투 분석 모듈 개발

프롬프트에 연락처 context 적용

🛠️Tomorrow:

말투 분석 모듈 개발

휴리스틱 대비 메일 데이터

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow:  

메일함/메일 전송 창에서 연락처 추가 팝업 UI

휴리스틱 대비 메일 데이터

⚠️Blockers:

예비군

## 회의 내용 요약

1. Iteration 4 스케줄 시트 마무리

Iteration 5에서는 남은 개발 업무 거의 없도록, 태스크별 완료 기한 가능한 당겨보기

2. 보낸 메일함 UI 수정

보낸 메일함 전환 UI를 메일함 화면 상단으로 이동

3. 프롬프트 엔지니어링: 프롬프트 성능 평가 방법?

정량적인 평가는 어렵고, 결국 정성적으로 평가하는 것이 최선일 듯

발표에서는 말투 반영 모델 적용 전후의 차이를 보여주는 식으로

일단 이번 주 TA 미팅에서 조교님과도 상의해 보기로…

4. 휴리스틱 대비 메일 데이터

회사 팀 동료/회사 상사/친구/교수님/조교님

하나씩 맡아서 해당 관계에 어울리는 메일 데이터 전송

+ 메일함에서 저장된 연락처면 표시해 주는 UI 필요

# 2025-11-04(21:00 - 22:00)

## 🧑‍💻김소원

✅Today:

ec2 이슈 해결(메모리 이슈)

메일 생성 planner 모델 및 생성물 검증 구현

🛠️Tomorrow:

메일 생성 planner 모델 및 생성물 검증 구현

⚠️Blockers:

예비군

## 🧑‍💻맹준호

✅Today: 

🛠️Tomorrow: 

안드로이드 테스트 보완

보낸 메일함 UI 개선

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

🛠️Tomorrow:

안드로이드 테스트 보완

Heuristic Evaluation 준비(UI 개선 등)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

말투 분석 모듈 개발: 메일 분석까지는 완료

🛠️Tomorrow:

말투 분석 모듈 개발 진행

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일함에서 연락처 추가하는 기능

연락처 신규 추가 시, 기존에 해당 연락처로 보냈던 메일 분석 UI

🛠️Tomorrow:  

프론트엔드 태스크 진행

프롬프트 검토 및 피드백

⚠️Blockers:

## 회의 내용 요약

1. 메일 생성 과정

메일 생성 planner 모델(CoT랑 유사) + 생성 후에 생성물 검증 단계

검증은 LLM으로 진행, 검증 결과 재생성 필요하면 재생성 진행 후 프론트엔드로 전달

plan 부분을 유저에게도 표시? (ChatGPT가 사고하는 과정 출력해주는 것처럼)

2. 프론트엔드 태스크 중간 점검

i. 시간 적절한 양식으로 바꾸기: 타임 존 안드로이드 설정

ii. 메일함 연락처 동기화 : 연락처가 저장되면 메일함에서 연락처 기준 이름으로 바꾸기, 연락처 추가 버튼 없애기

iii. 연락처 ui 수정(네비게이션 바 겹침 문제 + 상단 네비게이션 위치 다름)

iv. 실제 연락처에서도 분석 버튼 기능 넣기(만약 사용한다면)

v. 웹소켓 연결 로그 확인

vi. 전송창 하나로 통일 ui

vii. 메일 ai 생성했을 때 되돌리기하는 ui  

viii. 실행취소 기능 연결(요청할 때 저장해놓고, 뒤로돌리기)

ix. 앱에 사용자 이름 등록

# 2025-11-05(21:00 - 21:40)

## 🧑‍💻김소원

✅Today:

메일 생성 planner 모델 및 생성물 검증 구현

🛠️Tomorrow:

메일 목록 요청 버그 수정(Gmail API 관련)

planner 모델 개선 후 PR 올리기

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 보완

보낸 메일함 UI 개선(메일함 상단에서 받은메일함/보낸메일함 전환)

🛠️Tomorrow: 

안드로이드 테스트 추가

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

안드로이드 테스트 보완(ContactBookRepository 유닛 테스트)

Heuristic Evaluation 대비 UI 개선 및 버그 수정

🛠️Tomorrow:

SSE 스트리밍 이슈 해결

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

말투 분석 모듈 개발 마무리

🛠️Tomorrow:

실시간 추천 프롬프트 수정(연락처의 context 반영)

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

이메일 date 포맷 수정

연락처 UI 수정(네비게이션 바 겹침 해결 등), 메일 작성창 UI 개선

🛠️Tomorrow:  

메일 생성 실행 취소(되돌리기) 기능 구현

실시간 추천 프롬프트 검토

⚠️Blockers:

## 회의 내용 요약

1. EmailDAO 이슈

emailItem의 date 필드와 dateRaw 필드 구별 필요

2. 메일 목록 refresh 이슈

{"detail":"Gmail API error: <HttpError 400 when requesting https://gmail.googleapis.com/batch/gmail/v1 returned \"Inner request count exceeds the limit. Received: 108, Limit: 100\". Details: \"Inner request count exceeds the limit. Received: 108, Limit: 100\">"}

Gmail API로 메일 목록 요청 시 batch당 100개 제한이 있어 에러 발생

백엔드에서 해결 가능

# 2025-11-06(18:30 - 19:00)

## 🧑‍💻김소원

✅Today:

AI 생성 planner, validator 구현

🛠️Tomorrow:

첨부파일 AI 분석 구현

현재 메일 생성 프롬프트 유저가 확인하는 API

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 추가

🛠️Tomorrow: 

웹소켓 lifecycle 관리

안드로이드 테스트 추가

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

TA 미팅 자료 준비

🛠️Tomorrow:

그룹 수정 UI

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

HE 대비 에러 해결

🛠️Tomorrow:

실시간 추천 user context 관련 이슈 해결

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

HE 대비 에러 해결

답장 화면 기능 추가

🛠️Tomorrow:  

프롬프팅 구체화

⚠️Blockers:

## 회의 내용 요약

1. Heuristic Evaluation 추가 수정 사항

슬랙에 정리

2. refresh token 버그 수정

interceptor를 정의해서 401 뜨면 refresh 요청, 이 요청도 실패 시 로그아웃

# 2025-11-07(22:00 - 23:40)

## 🧑‍💻김소원

✅Today:

planner 구현 마무리 및 테스트 준비

첨부파일 AI 분석 구현 방법 고안

현재 메일 생성 프롬프트 유저가 확인하는 API

🛠️Tomorrow:

첨부파일 AI 분석 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 추가

웹소켓 lifecycle 관리(웹소켓이 정상적으로 닫히지 않는 이슈 해결 중)

🛠️Tomorrow: 

안드로이드 테스트 추가

메일 작성 UI 개선

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

그룹 정보 수정 UI

메일함 FAB 위치 이슈 해결

🛠️Tomorrow:

그룹 정보 수정 UI 개선

첨부파일 구현 관련 조사

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

실시간 추천 user context 관련 이슈 해결

🛠️Tomorrow:

말투 분석 로직 PR 수정

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

프롬프트 개선(스키마 거의 완성)

🛠️Tomorrow:  

프롬프트 개선 및 테스트 준비

HE 관련 각종 UI 개선

⚠️Blockers:

## 회의 내용 요약

1. planner 모델 유무 AB 테스트 진행

4문제로 진행 결과 planner 유무가 크게 차이가 있진 않았음…

2. 첨부파일 관련 구현 어떻게 할지

첨부파일 다운로드, 미리보기: 관련 라이브러리 있는지 찾아보기로

첨부파일 AI 분석

3. UI 개선점들

메일 전송: 연락처 드롭다운, 연락처 추가 버튼 가시성 향상, 연락처 쌓일 때 어떻게 표시할지

그룹 상세: 그룹 설명 길 때 overflow 처리, 그룹 멤버 많을 때 어떻게 표시할지

# 2025-11-08(온라인)

## 🧑‍💻김소원

✅Today:

planner, validator PR

메일 조회/전송 API에 첨부파일 추가

첨부파일 다운로드 API 구현

🛠️Tomorrow:

첨부파일 AI 분석 API 구현

메일 작성 시 프롬프트 보여주는 API 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 추가

🛠️Tomorrow: 

안드로이드 테스트 마무리

메일 작성 UI 개선

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

그룹 상세 UI 개선

연락처 검색 기능

🛠️Tomorrow:

연락처 상세 UI 개선

첨부파일 처리 구현(프론트엔드)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

🛠️Tomorrow:

말투 분석 로직 PR 수정

메일 생성 프롬프트에 말투 분석 포함되도록 프롬프트 수정

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

말투 분석 로직 스키마 정리 및 공유

🛠️Tomorrow:  

HE 관련 각종 UI 개선

⚠️Blockers:

# 2025-11-09(온라인)

## 🧑‍💻김소원

✅Today:

프롬프트 프리뷰 구현

첨부파일 AI 분석 구현

🛠️Tomorrow:

발신 메일 API 수정(받는 사람 메일 전달되도록)

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 오류 수정

🛠️Tomorrow: 

메일 수신함 검색 기능 개선

메일 작성 UI 개선

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

연락처 상세에서 메일 작성창 이동 기능 구현

🛠️Tomorrow:

연락처 상세 UI 개선

첨부파일 처리 구현(프론트엔드)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

말투 분석 모듈 구현 마무리 및 로컬 테스트

메일 생성 프롬프트에 말투 분석 포함되도록 프롬프트 수정

🛠️Tomorrow:

배포환경에서 말투 분석 모듈 작동 확인

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

이메일 임시 저장 기능 구현

메일 전송 시 메시지 알림 배너로 변경

메일함 하단 내비게이션 스크롤 멈췄을 때 보이도록 수정

🛠️Tomorrow:  

메일 전송창 UI 개선

(실시간 추천 적용 스와이프, redo/undo, 프롬프트 프리뷰 등)

⚠️Blockers:

# 2025-11-10(21:00 - 21:40)

## 🧑‍💻김소원

✅Today:

메일 HTML 관련 이슈 해결

발신 메일 API 수정(받는 사람 메일 전달되도록)

🛠️Tomorrow:

그룹 API 수정(심볼 이모지 추가 등)

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 오류 수정

메일 작성창 연락처 검색

🛠️Tomorrow: 

안드로이드 테스트 마무리

프로필 화면 UI

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

연락처 상세 UI 개선 및 연락처 정보 수정 기능

🛠️Tomorrow:

그룹 상세에서 멤버 추가/삭제 UI

연락처 상세에서 그룹 변경 UI

첨부파일 처리 구현(프론트엔드)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

배포환경에서 말투 분석 모듈 작동 확인

🛠️Tomorrow:

프롬프트 완성 후 적용

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

임시 저장 기능 구현 마무리

실시간 추천 적용 버튼을 스와이프로 변경

실시간 추천 뜨는 위치 수정…이슈가 좀 있음

🛠️Tomorrow:  

메일 전송창 xml로 리팩토링

⚠️Blockers:

## 회의 내용 요약

1. 메일 첨부파일 관련

pdf, txt, xlsx, docx 파일 처리 가능, 10MB 제한

API는 구현 완료

2. 프롬프트 및 앱 테스트

이번 주 중 말투 분석 모듈에 대한 A/B 테스트

다음 주 중 유저 테스트, 유저 수가 적은 만큼 유저를 잘 선정해야…

# 2025-11-11(21:00 - 21:50)

## 🧑‍💻김소원

✅Today:

그룹 API 수정(심볼 이모지 등)

🛠️Tomorrow:

사용자 정보 API

프롬프트 A/B 테스트 대비 코드 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 마무리

로그아웃 구현

🛠️Tomorrow: 

안드로이드 테스트 마무리

프로필 화면 UI(이름/정보 수정)

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

그룹 상세에서 멤버 추가/삭제 UI

연락처 상세에서 그룹 변경 UI

🛠️Tomorrow:

메일함 개선(보낸 메일함에서 받는 사람 표시 등)

첨부파일 처리 구현(프론트엔드)

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

🛠️Tomorrow:

프롬프트 개선 사항 적용 

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일 작성창 xml 리팩토링

실시간 추천에 스와이프 적용

🛠️Tomorrow:  

메일 작성창 UI 개선(AI 생성 undo/redo, 프롬프트 프리뷰 등)

⚠️Blockers:

## 회의 내용 요약

1. 프롬프트 수정

lexical style, grammar patterns, emotional tone을 축으로 각각에 세부 항목

수치 매기려던 항목들: 줄글로 분석하고 근거 밝히도록

말투 분석 결과 보기 위해 보낸 메일 데이터 필요

2. 사용자 프로필

두 가지 항목으로 구성: 사용자 이름, 사용자 정보 자유 기입

사용자 정보에는 소속 정보 등 자유롭게 기입하도록

# 2025-11-12(21:00 - 21:20)

## 🧑‍💻김소원

✅Today:

그룹 심볼 이모지 API

사용자 정보 API

서버 세팅

🛠️Tomorrow:

서버 세팅

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프로필 화면 UI(이름/정보 수정)

🛠️Tomorrow: 

안드로이드 테스트 에러 수정

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

메일함 개선(보낸 메일함에서 받는 사람 표시 등)

첨부파일 처리 구현(프론트엔드)

🛠️Tomorrow:

TA 미팅 자료 준비

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

말투 분석 프롬프트 완성

실시간 추천 parsing 로직 추가

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일 작성창 UI 개선 PR

(undo/redo, 실시간 추천 스와이프, 프롬프트 프리뷰 등)

🛠️Tomorrow:  

⚠️Blockers:

## 회의 내용 요약

1. 프롬프트 테스트

형식 수정 필요할지? 일단 현재 프롬프트로 테스트 진행해보기

HE 대비 준비했던 계정에 각자 보낸 메일 데이터 쌓기

2. 메일 작성창 UI

실시간 추천 스와이프 직후 임시저장 시, 스와이프로 넣은 내용 저장이 안되는 이슈 있음

수정/변경 사항들 익일 소개원실 수업 시간에 공유

# 2025-11-13(18:30 - 19:00)

## 🧑‍💻김소원

✅Today:

서버 세팅

🛠️Tomorrow:

프롬프트 테스트 스크립트

⚠️Blockers:

서버 세팅 중 이슈

## 🧑‍💻맹준호

✅Today: 

🛠️Tomorrow: 

안드로이드 테스트 에러 수정

그룹 심볼 이모지 UI

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

TA 미팅 자료 준비

🛠️Tomorrow:

첨부파일 프리뷰/외부 앱 연결 구현

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

🛠️Tomorrow:

백엔드 테스트 코드 추가

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow:  

메일 작성창 UI 개선

⚠️Blockers:

# 2025-11-14(22:00 - 22:30)

## 🧑‍💻김소원

✅Today:

프롬프트 테스트 스크립트 작성 중

🛠️Tomorrow:

첨부파일 분석 프롬프트 개선

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

안드로이드 테스트 오류 수정

🛠️Tomorrow: 

그룹 심볼 이모지 UI

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

첨부파일 프리뷰/외부 앱 연결 구현

🛠️Tomorrow:

첨부파일 프리뷰 개선

프론트엔드 코드 리뷰

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

백엔드 테스트 코드 작성 시작

🛠️Tomorrow:

백엔드 테스트 코드 마무리

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

🛠️Tomorrow:  

메일 작성창 UI 개선

⚠️Blockers:

# 2025-11-15(온라인)

## 🧑‍💻김소원

✅Today:

첨부파일 AI 분석 에러 픽스

첨부파일 분석 프롬프트 개선

🛠️Tomorrow:

프롬프트 테스트 코드 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

테스트 코드 수정 및 추가

그룹 심볼 이모지 UI

🛠️Tomorrow: 

테스트 검토

앱 사용성 개선

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

연락처 검색창 OnBackPressedCallback 수정

프론트엔드 코드 리뷰 및 프롬프트 프리뷰 에러 픽스

🛠️Tomorrow:

Iter4 제출물 준비

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

백엔드 테스트 코드 PR

🛠️Tomorrow:

 Iter5 준비

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일 작성창 UI 개선

(메일 수신자 여러 명일 때 FlowRow 처리, 이메일 입력 시 등록된 연락처 목록 표시 및 연락처 추가 지원, 버튼 위치 수정 등)

프롬프트 프리뷰 UI api 연동

🛠️Tomorrow:  

Iter5 준비

⚠️Blockers:

# 2025-11-16(온라인)

## 🧑‍💻김소원

✅Today:

프롬프트 테스트 스크립트 작성

🛠️Tomorrow:

Iter5 준비

말투 분석 테스트 데이터(보낸 메일) 준비

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

앱 사용성 개선

🛠️Tomorrow: 

Iter5 준비

말투 분석 테스트 데이터(보낸 메일) 준비

⚠️Blockers:

## 🧑‍💻박재완(PM)

✅Today: 

데모영상 촬영 등 Iter4 제출물 준비

🛠️Tomorrow:

Iter5 준비

말투 분석 테스트 데이터(보낸 메일) 준비

⚠️Blockers: 

## 🧑‍💻우수연

✅Today: 

Iter5 준비

🛠️Tomorrow:

Iter5 준비

말투 분석 테스트 데이터(보낸 메일) 준비

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

Iter5 준비

🛠️Tomorrow:  

Iter5 준비

말투 분석 테스트 데이터(보낸 메일) 준비

⚠️Blockers:

## 회의 내용 요약

1. UI 개선점

그룹 이모지 표시되지 않는 이슈 있음

메일 생성 시 planner 사용 여부를 유저에게 물어볼지?

# 2025-11-17(21:00 - 21:50)

## 🧑‍💻김소원

✅Today:

프롬프트 테스트용 코드 api 구현 (PR)

🛠️Tomorrow:

테스트용 api 수정 (few shot 버전 추가)

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 추가 (PR)

🛠️Tomorrow: 

프론트 리팩토링, 프론트 테스트 수정

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

그룹 이모지 기능 관련 이슈 해결 (PR)

🛠️Tomorrow:

메일 첨부파일 전송, 프론트 디자인 패턴 적용 검토

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

iteration 5 회의 준비

🛠️Tomorrow:

프롬프트 테스트 계획 수립, 백엔드 리팩토링 검토

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

플래너 상태 표시 기능 구현 시작

🛠️Tomorrow:  

플래너 상태 표시 기능 구현 마무리

⚠️Blockers:

## 회의 내용 요약

iteration 5 태스크 논의 및 스케줄표 작성

# 2025-11-18 (21:00 - 21:50)

## 🧑‍💻김소원

✅Today:

프롬프트 테스트 api (few shot 추가) 수정

🛠️Tomorrow:

API PR, 도메인 인증서 설정, 스트리밍 확인 및 수정

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트코드 추가 (coverage 55%), 코드 중복 리팩토링 (수신함 / 발신함 관련)

🛠️Tomorrow: 

프론트 테스트코드 추가

⚠️Blockers:

## 🧑‍💻박재완

✅Today: 

첨부파일 보내는 거 구현 + UI 수정 

🛠️Tomorrow:

프론트 디자인 패턴 적용, 에러 로그 관련 수정

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

프롬프트 테스트 계획 수립, 백엔드 디자인 패턴 적용 검토

🛠️Tomorrow:

프롬프트에 유저 프로필 포함, 백엔드 테스트 코드 추가

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

플래너 UI 구현

🛠️Tomorrow:  

프롬프트 테스트용 메일 전송, 반응형 UI 수정 

⚠️Blockers:

백엔드 스트리밍과 연동

## 회의 내용 요약

프롬프트 테스트 계획 공유 및 논의

메일 생성 언어 설정(유저 프로필에서)이 필요함

# 2025-11-19 (21:00 - 21:40)

## 🧑‍💻김소원

✅Today:

도메인 설정, 플래너 스트리밍 관련 이슈

🛠️Tomorrow:

연락처 추가 시 보냈던 메일을 Gmail API로 불러오도록 구현

⚠️Blockers:

안드로이드 SSE Client

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 코드 (60%) 

🛠️Tomorrow: 

프론트 테스트 코드 작성

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

첨부파일 / 실시간 추천 기능 관련 수정 PR, 디자인 패턴 적용 부분 확인

🛠️Tomorrow:

디자인 패턴 적용할 부분 확인

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

프롬프트에 UserProfile 포함하도록 수정 PR 

🛠️Tomorrow:

백엔드 테스트 코드 수정 및 추가, TA 미팅 준비, 분석 프롬프트 수정

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

테스트 메일 전송 

🛠️Tomorrow:  

테스트 메일 전송 마무리, 스트리밍 확인

⚠️Blockers:

## 회의 내용 요약

플래너 스트리밍 (일부로 지연보다 SSE Client 부터 확인) 관련 이슈

분석 프롬프트에서 각 필드별로 확실한 evidence가 없으면 None으로 두기로

planner 프롬프트에서는 분석 부분을 빼도록

# 2025-11-20 (온라인)

## 🧑‍💻김소원

✅Today:

연락처 추가 시 메일 불러와서 분석하는 기능 구현 시작

🛠️Tomorrow:

연락처 추가 시 메일 불러와서 분석하는 기능 구현 완성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 추가

🛠️Tomorrow: 

X

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

코드 내 design pattern 확인 및 정리, 메일 생성 관련 hotfix 

🛠️Tomorrow:

UI 수정 (이모지 picker, 메일 상세에서 연락처 추가 등)

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

TA 미팅 준비, 말투 분석 프롬프트 수정

🛠️Tomorrow:

프롬프트 테스트 초안 준비

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

프롬프트 테스트용 메일 전송, 스트리밍 이슈 해결

🛠️Tomorrow:  

스트리밍 이슈 해결

⚠️Blockers:

## 회의 내용 요약

- Android Test Coverage UI 빼고 계산해보기

# 2025-11-21 (22:00 - 22:30)

## 🧑‍💻김소원

✅Today:

연락처 추가 시 메일 불러와 말투 분석 PR, 말투 분석 프롬프트 수정

🛠️Tomorrow:

말투 분석 프롬프트 수정 PR, 스트리밍 문제 해결 (타임스탬프) 

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

X

🛠️Tomorrow: 

메일 스트리밍 문제 해결, 테스트 추가

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

메일 스트리밍 문제 해결

🛠️Tomorrow:

메일 스트리밍 문제 해결, 언어 설정 UI

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

프롬프트 테스트용 초안 생성

🛠️Tomorrow:

X

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일 스트리밍 문제 해결

🛠️Tomorrow:  

지메일 동기화 문제 (프론트, 읽음/안읽음)

⚠️Blockers:

## 회의 내용 요약

플래너 스트리밍 문제가 지속됨

# 2025-11-22 (온라인)

## 🧑‍💻김소원

✅Today:

스트리밍 테스트용 API 구현, 메일 분석 프롬프트 개선

🛠️Tomorrow:

메일 삭제 API 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

스트리밍 테스트용 엔드포인트 추가, 프론트 테스트 추가

🛠️Tomorrow: 

프론트 테스트 추가, 스트리밍 이슈 해결

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

스트리밍 이슈 해결중

🛠️Tomorrow:

프로필/연락처별 언어 설정 UI

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

X

🛠️Tomorrow:

프롬프트 테스트 진행

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

읽음/안읽음 동기화

🛠️Tomorrow:  

수신함 오류 해결

⚠️Blockers:

## 회의 내용 요약

# 2025-11-23 (온라인)

## 🧑‍💻김소원

✅Today:

X

🛠️Tomorrow:

메일 삭제 기능 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 추가

🛠️Tomorrow: 

스트리밍 테스트, 프론트 테스트 추가

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

프롬프트 테스트 수행 및 결과 정리

🛠️Tomorrow:

design document 검토

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

프론트 에러 수정 PR

🛠️Tomorrow:  

언어 설정 UI

⚠️Blockers:

## 회의 내용 요약

# 2025-11-24 (21:00 - 21:35)

## 🧑‍💻김소원

✅Today:

스트리밍 문제 해결, 메일 삭제 API 구현중

🛠️Tomorrow:

메일 삭제 기능 구현

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

스트리밍 테스트, 프론트 테스트 추가

🛠️Tomorrow: 

연락처 불러오는 문제 확인

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

X

🛠️Tomorrow:

언어 설정 UI, Design Pattern 적용

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

X

🛠️Tomorrow:

제목 없이 생성하면 제목 어떻게 나오는지 테스트, 백엔드 테스트 코드 작성

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

플래너 테스트

🛠️Tomorrow:  

UAT 대비 프론트 수정

⚠️Blockers:

## 회의 내용 요약

메일 스트리밍 이슈 해결 완료, 플래너 표시 기능은 간단하게 로딩중인 것만 알리기로

프롬프트 테스트 결과: 버전3가 자신의 말투를 매우 반영해서 정말 본인이 쓴 것 같다고 느낌

프론트 PR 리뷰 필요

내일부터 UAT 관련 논의 필요

포스터 준비도 미리미리하는 게 좋을듯

# 2025-11-25 (21:10 - 21:35)

## 🧑‍💻김소원

✅Today:

메일 삭제 API PR

🛠️Tomorrow:

첨부파일 분석 결과 메일 생성 프롬프트에 반영되게 수정

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 추가 PR

🛠️Tomorrow: 

프론트 테스트 추가 PR

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

언어 설정 UI PR

🛠️Tomorrow:

디자인 패턴 적용, UI 개선 및 수정

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

제목 없이 프롬프트 테스트 재수행

🛠️Tomorrow:

백엔드 테스트 코드 추가, User story 작성

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

답장 옵션 형식 고정 및 UI 수정

🛠️Tomorrow:  

메일 삭제 (프론트) 구현

⚠️Blockers:

## 회의 내용 요약

메일 삭제 프론트에서도 휴지통 구현 필요함

User story 5개 

- 실시간 추천 기능
- 메일 생성 기능
- 주소록 추가 기능
- 첨부파일 분석 기능
- 답장 옵션 생성 기능

# 2025-11-26 (21:00 - 21:15)

## 🧑‍💻김소원

✅Today:

첨부파일 분석 내용 메일 프롬프트에 적용 PR

🛠️Tomorrow:

테스트 후 PR 마무리, 말투 분석 에러 확인

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 코드 추가

🛠️Tomorrow: 

프론트 테스트 코드 추가

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

언어 설정 UI 수정, Design Pattern

🛠️Tomorrow:

Design Pattern 정리, 그룹 이모지 설정 개선

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

User Story 작성, 백 테스트 코드 추가

🛠️Tomorrow:

TA 미팅 준비

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

메일 삭제 API 프론트 연동

🛠️Tomorrow:  

프론트 에러 로그 처리 

⚠️Blockers:

## 회의 내용 요약

# 2025-11-27 (온라인)

## 🧑‍💻김소원

✅Today:

첨부파일 분석 결과 메일, 답장 생성에 적용

메일 분석 관련 task bug fix

🛠️Tomorrow:

X

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 코드 추가

🛠️Tomorrow: 

X

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

디자인 패턴 적용

🛠️Tomorrow:

언어 설정 / 연락처 추가 / 첨부파일 분석 등 fix

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

TA 미팅 준비

🛠️Tomorrow:

UAT Sheet 보완

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

프론트 에러 로그 처리 

🛠️Tomorrow:  

프론트 에러 로그 처리 

⚠️Blockers:

## 회의 내용 요약

프롬프트 생성 테스트에 대한 표본이 더 필요함 (이사람이 보낸 메일들을 주고, v1, v2, v3 중에 뭐가 제일 나은가요?)

휴대폰 기종마다 UI가 달라짐 (테스트 휴대폰인 울트라에 맞추는게)

# 2025-11-28 (22:00 - 22:40)

## 🧑‍💻김소원

✅Today:

X

🛠️Tomorrow:

백엔드 아키텍처 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

X

🛠️Tomorrow: 

프론트 테스트 커버리지 80% 

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

UI 문제 수정

🛠️Tomorrow:

테스트용 팝업 구현

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

X

🛠️Tomorrow:

실시간 추천 기능 수정, 백엔드 테스트 코드 추가

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

프론트 로그 처리, 답장 관련 에러 수정

🛠️Tomorrow:  

포스터 디자인 

⚠️Blockers:

## 회의 내용 요약

# 2025-11-29 (온라인)

## 🧑‍💻김소원

✅Today:

백엔드 ER 다이어그램, 하이레벨 아키텍처 업데이트

🛠️Tomorrow:

UAT 시나리오 작성

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

프론트 테스트 코드 작성

🛠️Tomorrow: 

프론트 테스트 코드 작성

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

테스트 버전 앱 구현

🛠️Tomorrow:

UAT Sheet 작성, 테스트 버전 앱 구현

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

실시간 추천 기능 프롬프트 수정, 백엔드 테스트 코드 추가

🛠️Tomorrow:

iter5 제출물 준비

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

포스터 준비

🛠️Tomorrow:  

프론트 에러 fix

⚠️Blockers:

## 회의 내용 요약

# 2025-11-30 (온라인)

## 🧑‍💻김소원

✅Today:

UAT 시나리오 작성

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻맹준호

✅Today: 

UAT sheet 작성, 프론트 테스트 코드 작성

🛠️Tomorrow: 

⚠️Blockers:

## 🧑‍💻박재완

✅Today:

UAT sheet 작성, 실시간 추천 기능 성능 개선

🛠️Tomorrow:

⚠️Blockers: 

## 🧑‍💻우수연 (PM)

✅Today: 

UAT sheet 작성, iter5 제출물 준비

🛠️Tomorrow:

⚠️Blockers:

## 🧑‍💻이상우

✅Today: 

UAT sheet 작성, 실시간 추천 프론트 로그 에러 fix

🛠️Tomorrow:  

⚠️Blockers:

## 회의 내용 요약
