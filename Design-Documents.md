# Project: Xend
<img width="244" height="111" alt="xend" src="https://github.com/user-attachments/assets/8b46d881-7ad8-4727-91fe-46e54c0e788d" />

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2025-10-05 | Initial draft |

# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture

<img width="1776"  alt="xend_architecture" src="https://github.com/user-attachments/assets/6989c077-842a-489c-8d8b-a0382c140987" />


- **Client (Android App)**
    
    The mobile client is implemented in Kotlin using Retrofit for network communication.
    
    It provides the user interface for composing emails, applying templates, and receiving AI-generated drafts or real-time suggestions.
    
- **DevOps**
    - **GitHub / GitHub Actions**: Source code is managed in GitHub. Every push or pull request triggers GitHub Actions for automated testing, Docker image building, and deployment.
    - **AWS EC2**: The backend services, including Django, Nginx, Celery, and the local GPU server, are hosted on an EC2 instance.
- **Server**
    - **Nginx Reverse Proxy**: Handles HTTPS termination, routes requests to Django, and manages static file delivery.
    - **Django + DRF Backend**: Acts as the core API gateway, managing authentication (via Google OAuth), user/group/template data, and orchestration of AI requests through LangChain.
    - **Amazon RDS (PostgreSQL)**: Stores user accounts, group rules, templates, and draft logs.
    - **Redis**: Used as a cache and as the Celery broker for background task scheduling.
    - **Gmail API**: Integrated via Google OAuth to fetch incoming emails, attachments, and to send drafts or replies directly from the user’s Gmail account.
- **AI Layer**
    - **LangChain Application**: Orchestrates different chains depending on request type: draft generation, real-time suggestion, or retrieval.
    - **OpenAI GPT API**: Used for generating full-length draft emails with high quality and tone adaptation.
    - **Local GPU Server (vLLM)**: Deployed on an NVIDIA GPU (L40S) to provide low-latency, token-by-token real-time writing suggestions.
    - **VectorDB** : Stores summarized attachment contents and previously accepted drafts for retrieval-augmented generation.
- **Background**
    - **Celery Worker**: Handles asynchronous tasks such as attachment parsing, PII masking, summarization, and indexing results into the vector database.
        
        This ensures that time-consuming processes do not block the main request-response cycle.
        

### 2.1.2 MVVM Diagram (Android)

```mermaid
flowchart LR
  subgraph View_Layer
    View["Compose/Reply Screens (Jetpack Compose)"]
  end

  subgraph ViewModel_Layer
    VM["ViewModel (ComposeViewModel, MailListViewModel, etc.)"]
  end

  subgraph Domain_Layer
    UseCase["Use Cases (GenerateDraft, RequestSuggestions, ApplyTemplate)"]
  end

  subgraph Data_Layer
    Repo["Repository (Remote API + Local Cache)"]
    API["Remote API (Django + DRF)"]
    Local["Local Store (Room)"]
  end

  subgraph AI_Retrieval
    Draft["Draft Generation (OpenAI GPT API via LangChain)"]
    Suggest["Realtime Suggestion (Local vLLM)"]
    Retriever["Vector DB (vectorDB)"]
  end

  View <--> VM
  VM --> UseCase
  UseCase --> Repo
  Repo --> API
  Repo --> Local

  API --> Draft
  API --> Suggest
  API --> Retriever

```

## 2.2 Class Diagrams and Data Models

### 2.2.1 Android Class Diagram (high-level)

```mermaid
classDiagram
direction LR

class App

%% === Activities ===
class MainActivity{
  +showHome()
}

class MailListActivity{
  +showMailList()
  +openMailDetail(threadId: String)
  +sendNewMail()
}

class WriteMailActivity{
  +composeMail()
  +editWithAI()
  +applyTemplate(id: String)
  +sendMail()
}

class ContactActivity{
  +showContacts()
  +showGroups()
  +openContactDetail(id: String)
  +openGroupDetail(id: String)
  +addContact()
}

class SettingsActivity{
  +showSettings()
  +setTone(tone: String)
  +toggleRealtimeSuggestion(enabled: Boolean)
}

%% === Fragments (under ContactActivity) ===
class ContactListFragment{
  +showContacts()
  +selectContact()
}

class GroupListFragment{
  +showGroups()
  +selectGroup()
  +addGroup()
}

class GroupDetailFragment{
  +loadGroup(id: String)
  +editGroup()
  +saveGroup()
}

%% === Other Fragments ===
class MailSearchFragment{
  +searchMail(query: String)
}

class TemplateAddFragment{
  +addTemplate()
  +saveTemplate()
}

%% === Models / Data ===
class MailModel{
  +id: String
  +name: String
  +subject: String
  +content: String
  +timestamp: Date
}

class Contact{
  +id: String
  +name: String
  +email: String
  +groupIds: List<String>
}

class Group{
  +id: String
  +name: String
  +defaultTone: String
  +signature: String
  +rulesJson: String
}

class Template{
  +id: String
  +name: String
  +content: String
}

%% === Repositories / Services ===
class MailRepository{
  +fetchMails(): List<MailModel>
  +fetchThread(id: String): List<MailModel>
  +sendMail(mail: MailModel)
  +searchMails(query: String): List<MailModel>
}

class DraftRepository{
  +generateDraft(outline: String, groupId: String, tone: String, threadId: String): Flow<String>
  +suggestInline(contextTail: String, tone: String, maxTokens: Int): Flow<String>
}

class ContactRepository{
  +listContacts(): List<Contact>
  +getContact(id: String): Contact
  +addContact(c: Contact)
  +updateContactGroups(id: String, groupIds: List<String>)
}

class GroupRepository{
  +listGroups(): List<Group>
  +getGroup(id: String): Group
  +saveGroup(g: Group)
  +deleteGroup(id: String)
}

class TemplateRepository{
  +listTemplates(): List<Template>
  +saveTemplate(t: Template)
  +getTemplate(id: String): Template
}

class SettingsRepository{
  +getTone(): String
  +setTone(t: String)
  +getRealtimeSuggestion(): Boolean
  +setRealtimeSuggestion(enabled: Boolean)
}

%% ===== Navigation / Flow =====
App --> MainActivity
MainActivity --> MailListActivity
MainActivity --> ContactActivity
MainActivity --> SettingsActivity

MailListActivity --> WriteMailActivity
MailSearchFragment --> MailListActivity

ContactActivity --> ContactListFragment
ContactActivity --> GroupListFragment
GroupListFragment --> GroupDetailFragment
ContactActivity --> GroupDetailFragment

TemplateAddFragment --> MainActivity

%% Repo usages
WriteMailActivity <--> MailRepository
WriteMailActivity --> DraftRepository
MailListActivity <-- MailRepository

ContactListFragment --> ContactRepository
GroupListFragment --> GroupRepository
GroupDetailFragment --> GroupRepository
GroupDetailFragment --> ContactRepository
TemplateAddFragment --> TemplateRepository
SettingsActivity --> SettingsRepository

%% Model references
MailModel --> MailListActivity
MailModel --> WriteMailActivity
ContactListFragment --> Contact
GroupListFragment --> Group
GroupDetailFragment --> Group
TemplateAddFragment --> Template

```

### 2.2.2 Backend Class Diagram (high-level)

```mermaid
classDiagram
direction TB

%% ===== users 앱 =====
class User {
  +id: UUID
  +email: str
  +display_name: str
  +google_sub: str
  +created_at: datetime
  +updated_at: datetime
  +__str__(): str
}
class UserSerializer {
  +Meta.model = User
  +Meta.fields = ["id","email","display_name"]
}

%% ===== auth_oauth 앱 =====
class OAuthToken {
  +id: UUID
  +user: FK(User)
  +access_token: str
  +refresh_token: str
  +expires_at: datetime
  +scopes: str
  +is_expired(): bool
  +refresh_if_needed(): OAuthToken
}
class OAuthTokenSerializer {
  +Meta.model = OAuthToken
  +Meta.fields = ["access_token","expires_at","scopes"]
}

%% ===== contacts 앱 =====
class Contact {
  +id: UUID
  +user: FK(User)
  +name: str
  +email: str
  +created_at: datetime
  +updated_at: datetime
  +assign_groups(group_ids: list~str~)
  +groups(): QuerySet~Group~
}
class Group {
  +id: UUID
  +user: FK(User)
  +name: str
  +default_tone: str
  +signature: str
  +rules_json: JSON
  +created_at: datetime
  +updated_at: datetime
  +members(): QuerySet~Contact~
}
class GroupContact {
  +id: UUID
  +group: FK(Group)
  +contact: FK(Contact)
}
class ContactSerializer {
  +Meta.model = Contact
  +Meta.fields = ["id","name","email"]
}
class GroupSerializer {
  +Meta.model = Group
  +Meta.fields = ["id","name","default_tone","signature","rules_json"]
}

%% ===== templates 앱 =====
class Template {
  +id: UUID
  +user: FK(User)
  +name: str
  +content: Text
  +created_at: datetime
  +updated_at: datetime
  +apply_to_outline(outline: str): str
}
class TemplateSerializer {
  +Meta.model = Template
  +Meta.fields = ["id","name","content","updated_at"]
}

%% ===== drafts 앱 =====
class DraftLog {
  +id: UUID
  +user: FK(User)
  +group: FK(Group)
  +final_content_masked: Text
  +thread_id: str
  +created_at: datetime
  +mask_and_set(content: str)
}
class AttachmentSummary {
  +id: UUID
  +user: FK(User)
  +message_id: str
  +filename: str
  +mime: str
  +summary_text: Text
  +indexed: bool
  +created_at: datetime
  +set_summary(text: str)
  +mark_indexed()
}
class DraftLogSerializer {
  +Meta.model = DraftLog
  +Meta.fields = ["id","group","final_content_masked","created_at","thread_id"]
}
class AttachmentSummarySerializer {
  +Meta.model = AttachmentSummary
  +Meta.fields = ["id","message_id","filename","mime","summary_text","indexed","created_at"]
}

%% ===== settings 앱 =====
class AppSetting {
  +id: UUID
  +user: FK(User)
  +tone: str
  +realtime_suggestion: bool
  +updated_at: datetime
  +set_tone(t: str)
  +enable_realtime(b: bool)
}
class AppSettingSerializer {
  +Meta.model = AppSetting
  +Meta.fields = ["tone","realtime_suggestion","updated_at"]
}

%% ===== 관계선 =====
OAuthToken --> User
Contact --> User
Group --> User
GroupContact --> Group
GroupContact --> Contact
Template --> User
DraftLog --> User
DraftLog --> Group
AttachmentSummary --> User
AppSetting --> User
UserSerializer --> User
OAuthTokenSerializer --> OAuthToken
ContactSerializer --> Contact
GroupSerializer --> Group
TemplateSerializer --> Template
DraftLogSerializer --> DraftLog
AttachmentSummarySerializer --> AttachmentSummary
AppSettingSerializer --> AppSetting

```

### 2.2.3 DB Model (ER Diagram)

```mermaid
---
config:
  layout: dagre
---
erDiagram
    USER ||--|| CONTACT_BOOK : owns
    CONTACT_BOOK ||--o{ CONTACT : contains
    USER ||--o{ GROUP : owns
    USER ||--o{ TEMPLATE : owns

    GROUP ||--|| GROUP_POLICY : has
    GROUP ||--o{ CONTACT_GROUP : contains
    CONTACT ||--o{ CONTACT_GROUP : belongs_to
    CONTACT_GROUP ||--|| CONTACT_GROUP_POLICY : has

    USER ||--o{ SENT_MAIL : sends
    CONTACT ||--o{ SENT_MAIL : to_contact
    
    USER ||--|| GOOGLE_ACCOUNT : links

    USER {
      int id PK
      string email
      string name
    }
    CONTACT_BOOK {
      int id PK
      int user_id FK
    }
    CONTACT {
      int id PK
      int contact_book_id FK
      string name
      string email
      string relationship_tag
      string relationship_notes
    }
    GROUP {
      int id PK
      int user_id FK
      string name
    }
    GROUP_POLICY {
      int id PK
      int group_id FK
      string tone
      string signature
      string system_prompt
      string context_prompt
      string format_prompt
      string style_prompt
      int version
    }
    CONTACT_GROUP {
      int id PK
      int group_id FK
      int contact_id FK
    }
    CONTACT_GROUP_POLICY {
      int id PK
      int contact_group_id FK
      string tone_override
      string signature_override
      string system_prompt_override
      string context_prompt_override
      string format_prompt_override
      string style_prompt_override
      int version
    }
    TEMPLATE {
      int id PK
      int user_id FK
      int group_id FK
      string name
      string content
    }
    SENT_MAIL {
      int id PK
      int user_id FK
      int contact_id FK
      string content
      datetime sent_at
    }
    GOOGLE_ACCOUNT {
		  int id PK
		  int user_id FK
		  text access_token
		  text refresh_token
		  datetime expires_at
		  datetime created_at
		  datetime updated_at
		}
 
```

## 2.3 Implementation Details

### 2.3.1 Backend (Django REST)

| Name | Domain | Method | URL |
| --- | --- | --- | --- |
| Obtain JWT Token | User | POST | /user/google/callback/ |
| Reissue JWT Token | User | POST | /user/refresh/ |
| Logout | User | POST | /user/logout/ |
| Me | User | GET | /user/me |
| List contacts | Contacts | GET | /contacts |
| Create contact | Contacts | POST | /contacts |
| Get contact | Contacts | GET | /contacts/{contact_id} |
| Update contact | Contacts | PATCH | /contacts/{contact_id} |
| Delete contact | Contacts | DELETE | /contacts/{contact_id} |
| List groups | Groups | GET | /groups |
| Create group | Groups | POST | /groups |
| Get group | Groups | GET | /groups/{group_id} |
| Update group | Groups | PATCH | /groups/{group_id} |
| Delete group | Groups | DELETE | /groups/{group_id} |
| Get group policy | Groups | GET | /groups/{group_id}/policy |
| Update group policy | Groups | PATCH | /groups/{group_id}/policy |
| List group members | Groups | GET | /groups/{group_id}/members |
| Replace group members | Groups | PUT | /groups/{group_id}/members |
| Get per-contact override | Groups | GET | /groups/{group_id}/contacts/{contact_id}/policy |
| Update per-contact override | Groups | PATCH | /groups/{group_id}/contacts/{contact_id}/policy |
| List templates | Templates | GET | /templates |
| Create template | Templates | POST | /templates |
| Get template | Templates | GET | /templates/{template_id} |
| Update template | Templates | PATCH | /templates/{template_id} |
| Delete template | Templates | DELETE | /templates/{template_id} |
| Generate draft (SSE) | AI | POST | /ai/mail/generate/stream |
| Realtime suggestion (SSE) | AI | POST | /ai/mail/suggest/stream |
| Summarize attachments (async) | AI | POST | /ai/attachments/summarize |
| List Gmail threads | Gmail | GET | /mail/threads |
| Get Gmail thread | Gmail | GET | /mail/threads/{thread_id} |
| Send email (via Gmail) | Gmail | POST | /mail/send |

Conventions

- Auth: Bearer access token (issued after Google OAuth callback).
- Content-Type: application/json (SSE endpoints send text/event-stream).
- Pagination: cursor based with params limit, cursor. Response includes next_cursor when available.
- Error schema (all endpoints):
    
    { "error_code": "STRING", "message": "Human readable", "details": {...} }
    

### 1) User

### 1-1. Obtain JWT Token

**POST /user/google/callback/**

**Request**

```json
{
	"auth_code": "string"
}
```

**Response 200 OK**

- App login successful

```json
{
	"user": {
		"id": "string",
		"email": "string",
		"name": "string"
	}
	"jwt": {
		"access": "string",
		"refresh": "string"
	}
}
```

**Response 400 Bad reqeust**

- Missing auth_code in request body

```json
{
	"detail": "Authorization code is required."
}
```

- Server received a token response from Google, but it contained an error

```json
{
	"access_token": "string",
	"refresh_token": "string"
}
```

- Server received a response from Google’s userinfo endpoint, but it contained an error

```json
{
	"detail": "Email not provided by Google."
}
```

**Response 502 Bad Gateway**

- Server failed to obtain a token from Google

```json
{
	"detail": "Failed to get token from Google: ..."
}
```

- Server failed to obtain user information from Google

```json
{
	"detail": "Failed to get user info from Google: ..."
}
```

**Response 500 Internal Server Error**

- Server failed to encrypt the Google token

```json
{
	"detail": "Failed to encrypt tokens: ..."
}
```

- Failed to save user information to the database

```json
{
	"detail": "Failed to save Google account: ..."
}
```

### 1-2. Reissue JWT Token

**POST /user/refresh/**

**Request**

```json
{
	"refresh": "string"
}
```

**Response 200 OK**

```json
{
  "access": "string"
}

```

Response 401 Unauthorized

```json
{
	"detail": "Token is invalid or expired",
	"code": "token_not_valid"
}
```

### 1-3. Logout

**POST /user/logout/**

**Request**

```json
{ "refresh_token": "string" }
```

**Response 200 OK**

```json
{ "detail": "Successfully logged out" }
```

---

### 1-4. Me

GET /user/me

Response 200

```json
{
  "id": "string",
  "email": "string",
  "name": "string"
}

```

### 3) Contacts

### 3-1. List contacts

GET /contacts?limit=50&cursor=abc

Response 200

```json
{
  "items": [
    {
      "id": "string",
      "name": "string",
      "email": "string",
      "relationship_tag": "manager",
      "relationship_notes": "lab TA"
    }
  ],
  "next_cursor": "string or null"
}

```

### 3-2. Create contact

POST /contacts

Request

```json
{
  "name": "Prof. Kim",
  "email": "kim@example.edu",
  "relationship_tag": "professor",
  "relationship_notes": "CS101"
}

```

Response 201 – created contact

### 3-3. Get/Update/Delete

GET /contacts/{contact_id}

PATCH /contacts/{contact_id}

```json
{ "name": "string?", "relationship_tag": "string?", "relationship_notes": "string?" }

```

DELETE /contacts/{contact_id}

### 4) Groups and Policies

### 4-1. List groups

GET /groups

Response 200

```json
{
  "items": [
    { "id": "g1", "name": "Clients" }
  ]
}

```

### 4-2. Create/Update/Delete group

POST /groups

```json
{ "name": "Managers" }

```

PATCH /groups/{group_id}

```json
{ "name": "Managers (2025)" }

```

DELETE /groups/{group_id}

### 4-3. Group policy (group-level defaults)

GET /groups/{group_id}/policy

Response 200

```json
{
  "group_id":"g1",
  "tone":"Formal",
  "signature":"Best regards,\nAlice",
  "system_prompt":"You are a concise and polite assistant.",
  "context_prompt":"... (대화/배경 컨텍스트)",
  "format_prompt":"... (형식 지시)",
  "style_prompt":"... (문체 지시)",
  "version":3
}

```

PATCH /groups/{group_id}/policy

```json
{
  "tone":"Polite",
  "signature":"Sincerely,\nAlice",
  "system_prompt":"Keep it brief...",
  "context_prompt":"...",
  "format_prompt":"...",
  "style_prompt":"..."
}

```

- On update: increments version (for cache invalidation).

### 4-4. Group members

GET /groups/{group_id}/members

```json
{ "items": [ { "contact_id": "c1", "name": "Jane", "email": "j@x.com" } ] }

```

PUT /groups/{group_id}/members

```json
{ "contact_ids": ["c1","c2","c3"] }

```

- Replaces membership.

### 4-5. Per-contact override (within group)

GET /groups/{group_id}/contacts/{contact_id}/policy

Response 200

```json
{
  "contact_id":"c1",
  "tone_override":"Casual",
  "signature_override":null,
  "system_prompt_override":null,
  "context_prompt_override":null,
  "format_prompt_override":null,
  "style_prompt_override":null,
  "version":1
}

```

PATCH /groups/{group_id}/contacts/{contact_id}/policy

```json
{
  "tone_override":"Casual",
  "signature_override":"Cheers,\nAlice",
  "system_prompt_override":"Friendly tone; keep sentences short.",
  "context_prompt_override":null,
  "format_prompt_override":null,
  "style_prompt_override":null
}

```

- Null clears a field (falls back to group policy).

### 5) Templates

### 5-1. List templates

GET /templates?group_id=g1

Response 200

```json
{
  "items": [
    { "id": "t1", "name": "Weekly Report", "group_id": "g1", "updated_at": "2025-09-26T10:00:00Z" }
  ]
}

```

### 5-2. Create/Update/Delete

POST /templates

```json
{
  "name": "Weekly Report",
  "group_id": "g1",
  "content": "Subject: Weekly Report\n\nDear {{recipient_name}},\n..."
}

```

PATCH /templates/{template_id}

```json
{ "name": "Weekly Status", "content": "..." }

```

DELETE /templates/{template_id}

### 5-3. Get template

GET /templates/{template_id}

Response 200 – template detail

### 6) AI (Drafts and Suggestions)

### 6-1. Generate draft (SSE)

POST /ai/mail/generate/stream/

Request

```json
{
  "subject": "Project Kickoff Meeting",
  "body": "",
  "relationship": "Client",
  "situational_prompt": "Scheduling a kickoff meeting next week",
  "style_prompt": "Professional, friendly, concise",
  "format_prompt": "Greeting, body, closing",
  "language": "English"
}

```

SSE stream data (examples)

```
event: ready
data: {"ts":1730456789000}

event: subject
data: {"title":"Project Kickoff Meeting","text":"Project Kickoff Meeting\n\n"}

event: body.delta
data: {"seq":0,"text":"Hello {{RECIPIENT_NAME}}, "}

event: body.delta
data: {"seq":1,"text":"I hope you're doing well. We'd like to schedule a 45-minute kickoff meeting next week to align on scope, timeline, and deliverables. "}

event: body.delta
data: {"seq":2,"text":"Please let me know your availability on Tue–Thu (10:00–16:00). If those times don’t work, feel free to propose a few windows that do, and we will accommodate. "}

event: body.delta
data: {"seq":3,"text":"Looking forward to working together.\n\nBest regards,\n{{SENDER_NAME}}\n{{SENDER_TITLE}}\n{{CONTACT_EMAIL}} "}

event: done
data: {"reason":"stop","draft_log_id":"d123"}

```

### 6-2. Realtime suggestion (SSE)

POST /ai/mail/suggest/stream/

Request

```json
{
  "group_id": 11,
  "recipient_id": 101,
  "context_tail": "Could we",
  "language": "English",
  "tone": "Polite",
  "situational_prompt": "Follow-up after an interview",
  "style_prompt": "Professional and appreciative",
  "format_prompt": "Single-line completion",
  "max_tokens": 32
}

```

**SSE stream (example)**

```
event: ready
data: {"ts":1730456799000}

event: suggestion.delta
data: {"seq":0,"text":" schedule a brief call next week to discuss feedback and potential next steps?"}

event: done
data: {"reason":"stop"}
```

### 6-3. Summarize attachments (async)

POST /ai/attachments/summarize

Request

```json
{
  "message_id": "gmail-message-456",
  "mime": "application/pdf",
  "filename": "contract.pdf"
}

```

Response 202

```json
{ "task_id": "job-789", "status": "queued" }

```

- Worker extracts text and stores a short summary for retrieval.

---

### 7) Mail

### 7-1. List threads

GET /mail/threads?limit=20&cursor=abc

Response 200

```json
{
  "items": [
    {
      "thread_id": "t123",
      "snippet": "Re: Timeline update",
      "updated_at": "2025-09-26T05:20:00Z"
    }
  ],
  "next_cursor": "def"
}

```

### 7-2. Get thread

GET /mail/threads/{thread_id}

Response 200

```json
{
  "thread_id": "t123",
  "messages": [
    {
      "message_id": "m1",
      "from": "kim@example.edu",
      "to": ["you@xend.app"],
      "subject": "Timeline update",
      "body_preview": "Hi...",
      "has_attachments": true
    }
  ]
}
```

### 7-3. Send email

POST /mail/send

Request

```json
{
  "subject": "Meeting request",
  "body": "Dear Prof. Kim,...",
  "to": ["kim@example.edu"],
  "cc": [],
  "attachments": []  
}

```

Response 200

```json
{ "message_id": "gmail-message-999", "thread_id": "t123" }
```

# 3. Testing Plan

## 3.1 Unit & Integration Testing

### 3.1.1 Frontend Testing Plan

**Test Environment**

- Unit tests with JUnit + MockK + Coroutines Test + Turbine (Flow).
- UI/Instrumentation with Espresso (and Espresso-Intents where needed).
- MockWebServer to simulate REST and **SSE** (chunked/slow/aborted).
- Coverage collected with JaCoCo; thresholds will be finalized and enforced in CI from Iteration 3.

**Project Structure**

```
/app
  ├─ src/test/java/...           # Unit tests (ViewModel, Repository, Utils)
  └─ src/androidTest/java/...    # UI & integration (Espresso + MockWebServer)
```

**Key Test Areas**

- **ViewModel**
    - Draft streaming state machine: Idle → Loading → Streaming (first sentence timing checked against NFR) → Completed.
    - **SSE parser resilience**: event order (`ready → subject → body.delta* → done`), de-duplication, partial/merged chunks, early disconnects.
    - Error handling: timeouts, malformed data, 4xx/5xx → user-visible error + retry.
    - **Rules merge**: group defaults vs. per-contact overrides (override precedence).
    - **PII masking utility**: pre/post LLM masking behaviors and edge cases.
- **Repository/Model**
    - DTO mapping and error translation.
    - Attachment summary integration: reply suggestions reflect summarized key points.
- **UI (Espresso / Compose UI tests if applicable)**
    - Group & tone selection enables **Generate**; streaming shows a loading indicator and renders the first sentence promptly.
    - Inline reply options (positive/neutral/firm) appear and can be inserted into the editor.
    - Error surfaces (snackbar/toast) and **Retry** workflow.

**Running Tests**

- Android Studio: Run *Tests in '*`com.fiveis.xend'`
- CI: run unit + instrumentation + coverage report

### 3.1.2 Backend Testing Plan

**Test Environment**

- pytest, pytest-django, pytest-cov
- Factories: model_bakery or factory_boy; time control with freezegun
- External calls mocked: Google OAuth/Gmail, PDF summarizer (responses/requests-mock)

**Project Structure**

```
/xend-server
  ├─ manage.py
  ├─ apps/
  │   ├─ user/tests/        # auth & user tests
  │   ├─ mail/tests/           # OAuth/refresh/webhooks
  │   ├─ contacts/tests/          # group rules & overrides
  │   └─ ai/tests/              # prompt/rules, SSE, PII masking, attachments
  └─ tests/                     # project-level integration/E2E
      ├─ test_e2e_compose_flow.py
      └─ test_e2e_reply_with_pdf.py

```

**Key Test Focus**

- **Auth/OAuth**: code→token exchange, refresh, expired/invalid tokens, scope handling, user isolation.
- **PII masking**: applied before/after LLM calls; logs redacted.
- **Groups/Templates**: group defaults vs. per-contact overrides precedence; placeholder substitution and missing-field fallback.
- **Attachments**: PDF summary merged into reply suggestions; graceful fallback on summarizer failure.
- **SSE contract**: valid `event:`/`data:` frames, ordering, chunking/early disconnect handling.

**Running Tests**

- Local/CI: `pytest` (with coverage report)
- A small number of project-level integration tests validate end-to-end compose/reply flows.

## 3.2 Acceptance Testing (User Stories)

We will conduct UAT for five fixed stories (unchanged after Iteration 3). Each is written in Given–When–Then.

1. **Relationship Group & Tone Draft (US#1)**
    
    **Given** the user is on Compose with group “Manager” and tone “Polite”, **When** the user taps **Generate**, **Then** the draft reflects a polite tone appropriate for a manager.
    
2. **Apply Saved Template (US#2)**
    
    **Given** a “Weekly Report” template exists, **When** the user starts a new email and selects that template, **Then** the editor is populated with the template’s structure and fixed sections.
    
3. **Auto-Apply Group Rules (US#3)**
    
    **Given** the “Clients” group has a default tone and custom signature, **When** composing to that group, **Then** the draft applies the group tone and includes the custom signature.
    
4. **Inline Reply Options (US#4)**
    
    **Given** a received email is open, **When** the user taps **Reply**, **Then** at least three inline reply options (positive/neutral/firm) are displayed and can be inserted into the editor.
    
5. **Attachment-Aware Reply (US#5)**
    
    **Given** the received email includes a PDF contract, **When** the user requests an AI-generated reply, **Then** the suggestion references key points from the contract.