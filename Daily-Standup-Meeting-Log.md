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

