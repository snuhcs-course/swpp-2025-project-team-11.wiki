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
