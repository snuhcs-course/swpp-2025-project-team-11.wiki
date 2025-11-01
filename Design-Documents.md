# Project: Xend
<img width="244" height="111" alt="xend" src="https://github.com/user-attachments/assets/8b46d881-7ad8-4727-91fe-46e54c0e788d" />

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2025-10-05 | Initial draft |
| 2.0 | 2025-10-16 | Diagram changed |
| 3.0 | 2025-11-02 | Backend API and Testing changed |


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

<img width="3840" alt="Untitled diagram _ Mermaid Chart-2025-10-05-140830" src="https://github.com/user-attachments/assets/14fec6c9-f6c5-41f7-9c18-59086402afac" />


## 2.2 Class Diagrams and Data Models

### 2.2.1 Android Class Diagram (high-level)
<img width="1788" alt="mermaid-diagram-2025-10-16-100732" src="https://github.com/user-attachments/assets/55a5f69b-7ce6-4850-a31e-877a1d4066a3" />



### 2.2.2 Backend Class Diagram (high-level)
<img width="3840" alt="Untitled diagram _ Mermaid Chart-2025-10-05-140938" src="https://github.com/user-attachments/assets/310cd775-0582-4045-8692-d9ed4a2f04e7" />


### 2.2.3 DB Model (ER Diagram)
<img width="2605" alt="Untitled diagram-2025-10-15-124411" src="https://github.com/user-attachments/assets/4831f000-7bcb-4b23-a638-f183004d7f67" />


## 2.3 Implementation Details

### 2.3.1 Backend (Django REST)

| Name                          | Domain         | Method | URL                                             |
| ----------------------------- | -------------- | ------ | ----------------------------------------------- |
| Obtain JWT Token              | User           | POST   | /user/google/callback/                          |
| Reissue JWT Token             | User           | POST   | /user/refresh/                                  |
| Logout                        | User           | POST   | /user/logout/                                   |
| Me                            | User           | GET    | /user/me                                        |
| List contacts                 | Contacts       | GET    | /contacts                                       |
| Create contact                | Contacts       | POST   | /contacts                                       |
| Get contact                   | Contacts       | GET    | /contacts/{contact_id}                          |
| Update contact                | Contacts       | PATCH  | /contacts/{contact_id}                          |
| Delete contact                | Contacts       | DELETE | /contacts/{contact_id}                          |
| List groups                   | Groups         | GET    | /groups                                         |
| Create group                  | Groups         | POST   | /groups                                         |
| Get group                     | Groups         | GET    | /groups/{group_id}                              |
| Update group                  | Groups         | PATCH  | /groups/{group_id}                              |
| Delete group                  | Groups         | DELETE | /groups/{group_id}                              |
| Get group policy              | Groups         | GET    | /groups/{group_id}/policy                       |
| Update group policy           | Groups         | PATCH  | /groups/{group_id}/policy                       |
| List group members            | Groups         | GET    | /groups/{group_id}/members                      |
| Replace group members         | Groups         | PUT    | /groups/{group_id}/members                      |
| Get per-contact override      | Groups         | GET    | /groups/{group_id}/contacts/{contact_id}/policy |
| Update per-contact override   | Groups         | PATCH  | /groups/{group_id}/contacts/{contact_id}/policy |
| List templates                | Templates      | GET    | /templates                                      |
| Create template               | Templates      | POST   | /templates                                      |
| Get template                  | Templates      | GET    | /templates/{template_id}                        |
| Update template               | Templates      | PATCH  | /templates/{template_id}                        |
| Delete template               | Templates      | DELETE | /templates/{template_id}                        |
| Generate draft (SSE)          | AI             | POST   | /ai/mail/generate/stream                        |
| Realtime suggestion (SSE)     | AI             | POST   | /ai/mail/suggest/stream                         |
| Summarize attachments (async) | AI             | POST   | /ai/attachments/summarize                       |
| List Gmail threads            | Gmail          | GET    | /mail/threads                                   |
| Get Gmail thread              | Gmail          | GET    | /mail/threads/{thread_id}                       |
| Send email (via Gmail)        | Gmail          | POST   | /mail/send                                      |
| Generate reply options (SSE)  | AI             | POST   | /ai/mail/reply/stream                           |
| List emails                   | Mail           | GET    | /mail/emails                                    |
| Get email detail              | Mail           | GET    | /mail/emails/{message_id}                       |
| Mark email read/unread        | Mail           | PATCH  | /mail/emails/{message_id}/read                  |
| Send email                    | Mail           | POST   | /mail/emails/send                               |
| Test mail                     | Mail           | GET    | /mail/test                                      |
| List prompt options           | Prompt Options | GET    | /contact/prompt-options                         |
| Create prompt option          | Prompt Options | POST   | /contact/prompt-options                         |
| Get prompt option             | Prompt Options | GET    | /contact/prompt-options/{id}                    |
| Update prompt option          | Prompt Options | PATCH  | /contact/prompt-options/{id}                    |
| Delete prompt option          | Prompt Options | DELETE | /contact/prompt-options/{id}                    |
| Get contact context           | Contacts       | GET    | /contact/{contact_id}/context                   |
| Update contact context        | Contacts       | PATCH  | /contact/{contact_id}/context                   |
| Delete contact context        | Contacts       | DELETE | /contact/{contact_id}/context                   |
| List contact groups           | Groups         | GET    | /contact/groups                                 |
| Create contact group          | Groups         | POST   | /contact/groups                                 |
| Get contact group             | Groups         | GET    | /contact/groups/{id}                            |
| Update contact group          | Groups         | PATCH  | /contact/groups/{id}                            |
| Delete contact group          | Groups         | DELETE | /contact/groups/{id}                            |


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

### 6-4. Generate reply options (SSE)

POST /ai/mail/reply/stream/

Request

```json
{
  "message_id": "m123",
  "context": "Client asked for deadline update",
  "tone": "Polite",
  "language": "English"
}
```

**SSE stream (example)**

```
event: ready
data: {"ts":1730523001000}

event: reply_option.delta
data: {"seq":0,"text":"Thank you for your update — I’ll review the revised schedule and get back to you shortly."}

event: done
data: {"reason":"stop"}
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

### 7-4. Send email

POST /mail/emails/send

Request

```json
{
  "subject": "Follow-up",
  "body": "Hi, just checking in...",
  "to": ["client@example.com"],
  "cc": [],
  "attachments": []
}
```

Response 200

```json
{ "message_id": "m999" }
```

### 7-5. Test mail

GET /mail/test

Response 200

```json
{ "status": "ok" }
```

### 8-1. List prompt options

GET /contact/prompt-options

Response 200

```json
{
  "items": [
    {
      "id": 1,
      "name": "Polite",
      "tone": "Polite",
      "system_prompt": "You are a helpful assistant."
    }
  ]
}
```

### 8-2. Create prompt option

POST /contact/prompt-options

Request
```json
{
  "name": "Friendly",
  "tone": "Casual",
  "system_prompt": "Be friendly but concise."
}
```

Response 201

```json
{
  "id": 2,
  "name": "Friendly",
  "tone": "Casual"
}
```
### 8-3. Get / Update / Delete prompt option

GET /contact/prompt-options/{id}
PATCH /contact/prompt-options/{id}
DELETE /contact/prompt-options/{id}

Request (PATCH)

```json
{ "tone": "Formal" }
```

Response 200
```json
{
  "id": 2,
  "name": "Friendly",
  "tone": "Formal"
}
```
### 9-1. Get contact context

GET /contact/{contact_id}/context

Response 200
```json
{
  "contact_id": "c101",
  "recent_topics": [
    "Project feedback",
    "Budget review"
  ],
  "notes": "Prefers concise messages"
}
```

### 9-2. Update contact context

PATCH /contact/{contact_id}/context

Request
```json
{ "notes": "Updated after last meeting" }
```

Response 200
```json
{
  "contact_id": "c101",
  "notes": "Updated after last meeting"
}
```

### 10-1. List groups

GET /contact/groups

Response 200
```json
{
  "items": [
    { "id": 1, "name": "VIP Clients" }
  ]
}
```
### 10-2. Create / Update / Delete group

POST /contact/groups
```json
{ "name": "New Clients" }
```

# 3. Testing Plan

## 3.1 Unit & Integration Testing

### 3.1.1 Frontend Testing Plan

**Test Environment**

- Unit tests with JUnit + MockK + Coroutines Test + Turbine (Flow).
- UI/Instrumentation with Espresso (and Espresso-Intents where needed).
- MockWebServer to simulate REST and SSE (chunked/slow/aborted).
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