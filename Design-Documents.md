# Project: Xend
<img width="244" height="111" alt="xend" src="https://github.com/user-attachments/assets/8b46d881-7ad8-4727-91fe-46e54c0e788d" />

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2025-10-05 | Initial draft |
| 2.0 | 2025-10-16 | Diagram changed |
| 3.0 | 2025-11-02 | Backend API and Testing changed |
| 4.0 | 2025-11-16 | Android class diagram, Backend API and Testing updated |
| 5.0 | 2025-11-29 | Backend ER diagram, High-Level Architecture Diagram updated |
| 6.0 | 2025-11-30 | Backend API docs link, Test Coverage after Iteration 5, User stories for UAT updated |


# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture

<img width="2118" alt="xend_architecture" src="https://github.com/user-attachments/assets/1055736e-3c73-4436-9a96-bc96b0a75e19" />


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
<!--
<img width="1788" alt="mermaid-diagram-2025-10-16-100732" src="https://github.com/user-attachments/assets/55a5f69b-7ce6-4850-a31e-877a1d4066a3" />
-->
<img width="2418" height="900" alt="image" src="https://github.com/user-attachments/assets/52e55f10-5aba-486d-b237-0cf4e74e61b6" />



### 2.2.2 Backend Class Diagram (high-level)
<img width="3840" alt="Untitled diagram _ Mermaid Chart-2025-10-05-140938" src="https://github.com/user-attachments/assets/310cd775-0582-4045-8692-d9ed4a2f04e7" />


### 2.2.3 DB Model (ER Diagram)
<img width="4375" alt="Untitled diagram-2025-11-29-090120" src="https://github.com/user-attachments/assets/151514fb-2fc7-4d7f-acc8-4b104d5f2fb5" />


## 2.3 Implementation Details

### 2.3.1 Backend API (Django REST)
Using Swagger, the backend API request and response structures are automatically updated in the documentation at https://xend1.shop/api/docs/. 

Please refer to this page for details.

# 3. Testing Plan

## 3.1 Unit & Integration Testing

### 3.1.1 Frontend Testing Plan

**Test Environment**

- Unit tests with JUnit + MockK + Coroutines Test + Turbine (Flow).
- UI/Instrumentation with Espresso (and Espresso-Intents where needed).
- MockWebServer to simulate REST and SSE (chunked/slow/aborted).
- Coverage collected with JaCoCo.

**Project Structure**

```
/app
  ├─ src/test/java/com/fiveis/xend/           # Unit tests
  │   ├─ ui/
  │   │   ├─ view/
  │   │   │   ├─ ReplyComposeViewModelTest.kt
  │   │   │   └─ MailDetailViewModelTest.kt
  │   │   ├─ compose/
  │   │   │   ├─ MailComposeViewModelTest.kt
  │   │   │   └─ SendMailViewModelTest.kt
  │   │   ├─ inbox/InboxViewModelTest.kt
  │   │   ├─ search/SearchViewModelTest.kt
  │   │   ├─ login/LoginViewModelTest.kt
  │   │   └─ contactbook/
  │   │       ├─ ContactBookViewModelTest.kt
  │   │       ├─ AddContactViewModelTest.kt
  │   │       ├─ ContactDetailViewModelTest.kt
  │   │       ├─ GroupDetailViewModelTest.kt
  │   │       └─ AddGroupViewModelTest.kt
  │   ├─ network/
  │   │   ├─ MailReplySseClientTest.kt
  │   │   ├─ MailComposeSseClientTest.kt
  │   │   ├─ MailComposeWebSocketClientTest.kt
  │   │   ├─ RetrofitClientTest.kt
  │   │   ├─ TokenRefreshAuthenticatorTest.kt
  │   │   └─ ReplyOptionInfoTest.kt
  │   ├─ data/
  │   │   ├─ database/
  │   │   │   └─ ConvertersTest.kt
  │   │   ├─ model/
  │   │   │   ├─ EmailItemTest.kt
  │   │   │   ├─ ContactTest.kt
  │   │   │   ├─ GroupTest.kt
  │   │   │   ├─ AuthResponseTest.kt
  │   │   │   └─ [other model tests]
  │   │   ├─ repository/
  │   │   │   ├─ ContactBookRepositoryTest.kt
  │   │   │   └─ ContactBookUtilsTest.kt
  │   │   └─ source/
  │   │       └─ TokenManagerTest.kt
  │   └─ ExampleUnitTest.kt
  │
  └─ src/androidTest/java/com/fiveis/xend/    # UI & integration tests
      ├─ ui/
      │   ├─ compose/MailComposeScreenIntegrationTest.kt
      │   ├─ inbox/InboxScreenIntegrationTest.kt
      │   ├─ search/SearchScreenIntegrationTest.kt
      │   ├─ login/LoginScreenIntegrationTest.kt
      │   ├─ contactbook/
      │   │   ├─ ContactBookScreenIntegrationTest.kt
      │   │   ├─ ContactDetailScreenIntegrationTest.kt
      │   │   └─ GroupDetailScreenIntegrationTest.kt
      │   └─ view/
      │       ├─ MailDetailScreenIntegrationTest.kt
      │       └─ ReplyComposeScreenIntegrationTest.kt
      ├─ integration/
      │   ├─ MailComposeIntegrationTest.kt
      │   ├─ ContactBookIntegrationTest.kt
      │   ├─ TokenRefreshIntegrationTest.kt
      │   ├─ NavigationIntegrationTest.kt
      │   └─ InboxViewModelRepositoryIntegrationTest.kt
      ├─ network/
      │   ├─ MailComposeWebSocketIntegrationTest.kt
      │   └─ MailReplySseIntegrationTest.kt
      ├─ data/
      │   ├─ database/EmailDaoIntegrationTest.kt
      │   └─ source/TokenManagerIntegrationTest.kt
      └─ ExampleInstrumentedTest.kt
```

**Key Test Areas**

#### ViewModel Tests
- **ReplyComposeViewModel**
  - Draft streaming state machine: Idle → Loading → Streaming (first sentence timing checked against NFR) → Completed
  - SSE parser resilience: event order (`ready → options → option.delta* → option.done → done`), de-duplication, partial/merged chunks, early disconnects
  - Error handling: timeouts, malformed data, 4xx/5xx → user-visible error + retry
  - Reply options (positive/neutral/firm) can be inserted into the editor

- **MailComposeViewModel**
  - WebSocket connection and message streaming
  - Draft state management through streaming
  - Subject and body generation with SSE
  - First sentence timing verification
  - Error recovery and retry logic

- **InboxViewModel**
  - Silent background sync without loading spinner
  - Incremental email sync with `since_date`
  - Pull-to-refresh functionality
  - Pagination handling
  - Cache-first architecture verification

- **ContactBookViewModel / AddContactViewModel / GroupDetailViewModel**
  - Rules merge: group defaults vs. per-contact overrides (override precedence)
  - Contact/Group CRUD operations
  - Prompt option selection and persistence

#### Repository/Model Tests
- **DTO mapping and serialization/deserialization**
  - EmailItemTest, ContactTest, GroupTest, etc.
  - JSON parsing edge cases

- **Repository Tests**
  - ContactBookRepositoryTest: API integration
  - Error translation from API to domain layer
  - Attachment summary integration: reply suggestions reflect summarized key points

- **Database Tests**
  - ConvertersTest: List<String> ↔ String conversion
  - EmailDaoIntegrationTest: Room database operations
  - Migration tests (v1→v2→v3)

#### Network Tests
- **SSE Client Tests (MailReplySseClientTest, MailComposeSseClientTest)**
  - MockWebServer for SSE simulation
  - Event parsing: `event:` / `data:` frames
  - Chunked response handling
  - Slow/aborted connection scenarios
  - Reconnection logic

- **WebSocket Client Tests (MailComposeWebSocketClientTest)**
  - Connection establishment and heartbeat
  - Message streaming and parsing
  - Error handling and reconnection

- **RetrofitClientTest**
  - API client configuration
  - Interceptor chain verification

- **TokenRefreshAuthenticatorTest**
  - Token refresh on 401 responses
  - Concurrent request handling during refresh

#### UI Tests (Espresso / Compose UI)
- **MailComposeScreenIntegrationTest**
  - Group & tone selection enables **Generate**
  - Streaming shows loading indicator
  - First sentence renders promptly
  - Error surfaces (snackbar/toast) and **Retry** workflow

- **ReplyComposeScreenIntegrationTest**
  - Inline reply options (positive/neutral/firm) appear
  - Options can be inserted into editor
  - Streaming state visualization

- **ContactBookScreenIntegrationTest**
  - Contact/Group list display
  - Add/Edit/Delete operations
  - Navigation to detail screens

- **InboxScreenIntegrationTest**
  - Email list display from cache
  - Pull-to-refresh triggers incremental sync
  - Navigation to mail detail

- **LoginScreenIntegrationTest**
  - Google OAuth flow
  - Token storage after login
  - Navigation to inbox after auth

#### Integration Tests
- **MailComposeIntegrationTest**
  - End-to-end compose flow: ViewModel + Repository + SSE/WebSocket
  - Mock server responses
  - State propagation through layers

- **ContactBookIntegrationTest**
  - Contact/Group CRUD with API
  - Rules merge verification
  - Prompt option association

- **TokenRefreshIntegrationTest**
  - Token expiration and refresh flow
  - Authenticated request retry after refresh

- **NavigationIntegrationTest**
  - Screen transitions
  - Back stack management

- **InboxViewModelRepositoryIntegrationTest**
  - ViewModel + Repository + Database
  - Incremental sync verification
  - Cache invalidation

**Key Test Focus**

- **PII masking utility**: pre/post LLM masking behaviors and edge cases (future implementation)
- **Rules merge**: group defaults vs. per-contact overrides precedence
- **SSE resilience**: event order, de-duplication, partial chunks, early disconnects
- **NFR verification**: First sentence timing (< 3 seconds target)
- **Error handling**: Network failures, malformed responses, timeout scenarios
- **Database migrations**: v1→v2→v3 schema changes without data loss

**Running Tests**

- **Android Studio**: Run → Run 'Tests in 'com.fiveis.xend''
- **Command Line**:
  ```bash
  # Unit tests
  ./gradlew test

  # Instrumentation tests
  ./gradlew connectedAndroidTest

  # Coverage report
  ./gradlew jacocoTestReport
  ```
- **CI**: Automated execution on GitHub Actions with coverage threshold enforcement (Iteration 3+)

---

### 3.1.2 Backend Testing Plan

## Test Environment

- **Testing Frameworks**: Django Test Framework with coverage  
- **Factories**: model_bakery or factory_boy  
- **Time Control**: freezegun  
- **Mocked External Calls**: Google OAuth / Gmail API, PDF summarizer (responses or requests-mock)

**Project Structure**

```
/xend-server
  ├─ manage.py
  ├─ apps/
  │   ├─ user/
  │   │   └─ tests.py              # User model, auth tests
  │   ├─ mail/
  │   │   └─ tests.py              # OAuth, refresh, webhooks, Gmail API
  │   ├─ contact/
  │   │   └─ tests.py              # Contact/Group CRUD, rules, overrides
  │   └─ ai/
  │       └─ tests.py              # Prompt/rules, SSE, PII masking, attachments
  └─ tests/                        # Project-level integration/E2E
      ├─ test_e2e_compose_flow.py
      └─ test_e2e_reply_with_pdf.py
```

**Test Structure by Module**

#### apps/user/tests.py
```python
class UserModelTest(TestCase):
    # User creation, constraints, validation

class AuthViewTest(TestCase):
    # Google OAuth code→token exchange
    # Token refresh on expiration
    # Logout and token invalidation
    # Invalid/expired token handling
    # User isolation (can't access other users' data)
```

#### apps/mail/tests.py
```python
class GoogleOAuthTest(TestCase):
    # OAuth flow: code → access_token + refresh_token
    # Scope verification (Gmail read/send)
    # Token refresh when expired
    # Error handling: invalid code, network failure

class GmailAPITest(TestCase):
    # Email list fetching with pagination
    # Email detail retrieval
    # Email sending
    # Attachment handling
    # Error scenarios: 401, 403, 500

class MailWebhookTest(TestCase):
    # Gmail push notification handling (future)
```

#### apps/contact/tests.py
```python
class ContactGroupCRUDTest(TestCase):
    # Contact/Group create, read, update, delete
    # User isolation (can't access other users' contacts)

class PromptRulesMergeTest(TestCase):
    # Group default rules
    # Per-contact overrides
    # Override precedence: contact > group > default
    # Placeholder substitution: {sender_name}, {recipient_name}
    # Missing field fallback

class PromptOptionTest(TestCase):
    # Prompt option CRUD
    # Association with groups
    # Fewshot body retrieval for groups/single contacts
```

#### apps/ai/tests.py
```python
class MailGenerateStreamViewTest(TestCase):
    # SSE endpoint returns proper event stream
    # Event sequence: ready → subject → body.delta* → done
    # Payload validation: subject, body, to_emails
    # Error event on LLM failure

class MailReplyStreamViewTest(TestCase):
    # Reply SSE: ready → options → option.delta* → option.done → done
    # Multiple reply options (positive/neutral/firm)
    # Proper JSON structure in data fields

class PIIMaskingTest(TestCase):
    # PII detection: email, phone, SSN, credit card
    # Masking before LLM call
    # Unmasking after LLM response
    # Logs are redacted (no PII in logs)

class PromptContextBuildingTest(TestCase):
    # collect_prompt_context: fetches contact/group rules
    # build_prompt_inputs: merges context + user input
    # Fewshot retrieval: _fetch_fewshot_bodies_for_group/single
    # Placeholder substitution in prompts

class AttachmentSummaryTest(TestCase):
    # PDF attachment detected
    # Summary generated and merged into reply prompt
    # Graceful fallback on summarizer failure
    # Summary reflects key points in reply suggestions

class SSEUtilsTest(SimpleTestCase):
    # sse_event: proper formatting of event/id/data/retry
    # heartbeat: sends comment lines
    # Newline handling in data fields
```

#### tests/test_e2e_compose_flow.py
```python
class ComposeE2ETest(TestCase):
    # End-to-end: user login → select contact/group → generate draft
    # Full SSE stream: ready → subject → body.delta → done
    # Rules applied correctly
    # Draft saved to SentMail after streaming completes
```

#### tests/test_e2e_reply_with_pdf.py
```python
class ReplyWithPDFE2ETest(TestCase):
    # End-to-end: user views email with PDF attachment
    # PDF summary extracted
    # Reply options generated with summary context
    # SSE stream: ready → options → option.delta → option.done → done
    # Options reflect PDF content
```

**Key Test Focus**

- **Auth/OAuth**: code→token exchange, refresh, expired/invalid tokens, scope handling, user isolation
- **PII masking**: applied before/after LLM calls; logs redacted
- **Groups/Templates**: group defaults vs. per-contact overrides precedence; placeholder substitution and missing-field fallback
- **Attachments**: PDF summary merged into reply suggestions; graceful fallback on summarizer failure
- **SSE contract**: valid `event:`/`data:` frames, ordering, chunking/early disconnect handling
- **Error handling**: Network failures, invalid payloads, LLM errors, timeout scenarios
- **User isolation**: Users can only access their own emails, contacts, and groups

**Running Tests**

- **Local**:
  ```bash
  # All tests
  poetry run coverage run manage.py test

  # Coverage report
  poetry run coverage report
  ```

- **CI**: GitHub Actions runs `pytest --cov` on every push/PR
  - Coverage thresholds enforced from Iteration 3
  - Integration tests run against staging environment

**Mocking Strategy**

- **Google OAuth/Gmail API**: Use `responses` or `requests-mock` to simulate OAuth flow and Gmail API responses
- **LLM calls**: Mock `langchain` service to return predefined responses
- **PDF summarizer**: Mock external PDF service to return sample summaries
- **Time-sensitive tests**: Use `freezegun` to control current time

**Test Data Factories**

```python
# Example using model_bakery
from model_bakery import baker

def test_contact_with_group():
    group = baker.make('contact.Group', name='Colleagues')
    contact = baker.make('contact.Contact', group=group, email='alice@example.com')
    assert contact.group.name == 'Colleagues'
```

**Coverage Goals**

- **Target**: 80%+ line coverage by Iteration 3
- **Critical paths**: 100% coverage for auth, PII masking, rules merge, SSE streaming
- **CI enforcement**: PRs blocked if coverage drops below threshold

---

## 3.2 Test Coverage Summary

### Current Status (as of Iteration 5)

**Frontend Coverage(JaCoCo)**

<img width="2350" height="550" alt="image" src="https://github.com/user-attachments/assets/47d863d2-3996-49a3-8575-a81e0d2b4e7b" />

**Backend Test Coverage**

| Name                                                                                            |    Stmts |    Miss |   Cover |
| ----------------------------------------------------------------------------------------------- | -------: | ------: | ------: |
| apps/**init**.py                                                                                |        0 |       0 |    100% |
| apps/ai/**init**.py                                                                             |        0 |       0 |    100% |
| apps/ai/apps.py                                                                                 |        4 |       0 |    100% |
| apps/ai/constants.py                                                                            |        2 |       0 |    100% |
| apps/ai/migrations/0001_initial.py                                                              |        8 |       0 |    100% |
| apps/ai/migrations/0002_remove_contactanalysisresult_figurative_usage_and_more.py               |        4 |       0 |    100% |
| apps/ai/migrations/**init**.py                                                                  |        0 |       0 |    100% |
| apps/ai/models.py                                                                               |       28 |       0 |    100% |
| apps/ai/serializers.py                                                                          |       32 |       7 |     78% |
| apps/ai/services/**init**.py                                                                    |        0 |       0 |    100% |
| apps/ai/services/analysis.py                                                                    |        9 |       5 |     44% |
| apps/ai/services/attachment_analysis.py                                                         |       42 |      34 |     19% |
| apps/ai/services/chains.py                                                                      |       31 |       0 |    100% |
| apps/ai/services/graph.py                                                                       |       49 |      28 |     43% |
| apps/ai/services/mail_generation.py                                                             |      128 |      94 |     27% |
| apps/ai/services/models.py                                                                      |       42 |       0 |    100% |
| apps/ai/services/pii_masker.py                                                                  |      169 |      37 |     78% |
| apps/ai/services/prompt_preview.py                                                              |       10 |       7 |     30% |
| apps/ai/services/prompts.py                                                                     |       20 |       0 |    100% |
| apps/ai/services/reply.py                                                                       |       70 |       7 |     90% |
| apps/ai/services/utils.py                                                                       |      137 |      44 |     68% |
| apps/ai/tasks.py                                                                                |       87 |      68 |     22% |
| apps/ai/tests.py                                                                                |      617 |       5 |     99% |
| apps/ai/urls.py                                                                                 |        3 |       0 |    100% |
| apps/ai/views.py                                                                                |       82 |      28 |     66% |
| apps/contact/**init**.py                                                                        |        0 |       0 |    100% |
| apps/contact/admin.py                                                                           |        0 |       0 |    100% |
| apps/contact/apps.py                                                                            |        4 |       0 |    100% |
| apps/contact/migrations/0001_initial.py                                                         |        7 |       0 |    100% |
| apps/contact/migrations/0002_alter_promptoption_key.py                                          |        4 |       0 |    100% |
| apps/contact/migrations/0003_group_options_delete_groupoptionmap.py                             |        4 |       0 |    100% |
| apps/contact/migrations/0004_rename_relationship_role_contactcontext_recipient_role_and_more.py |        4 |       0 |    100% |
| apps/contact/migrations/0005_alter_contact_group_alter_contact_user_and_more.py                 |        6 |       0 |    100% |
| apps/contact/migrations/0006_group_background_color_group_emoji.py                              |        5 |       0 |    100% |
| apps/contact/migrations/**init**.py                                                             |        0 |       0 |    100% |
| apps/contact/models.py                                                                          |       58 |       5 |     91% |
| apps/contact/serializers.py                                                                     |      139 |      67 |     52% |
| apps/contact/tests.py                                                                           |      222 |       0 |    100% |
| apps/contact/urls.py                                                                            |        3 |       0 |    100% |
| apps/contact/views.py                                                                           |       75 |       0 |    100% |
| apps/core/**init**.py                                                                           |        0 |       0 |    100% |
| apps/core/mixins.py                                                                             |       12 |       1 |     92% |
| apps/core/models.py                                                                             |        6 |       0 |    100% |
| apps/core/utils/**init**.py                                                                     |        0 |       0 |    100% |
| apps/core/utils/docs.py                                                                         |        8 |       0 |    100% |
| apps/mail/**init**.py                                                                           |        0 |       0 |    100% |
| apps/mail/admin.py                                                                              |        0 |       0 |    100% |
| apps/mail/apps.py                                                                               |        4 |       0 |    100% |
| apps/mail/migrations/0001_initial.py                                                            |        6 |       0 |    100% |
| apps/mail/migrations/0002_email_is_unread.py                                                    |        4 |       0 |    100% |
| apps/mail/migrations/0003_sentmail_delete_email_and_more.py                                     |        6 |       0 |    100% |
| apps/mail/migrations/0004_attachmentanalysis.py                                                 |        6 |       0 |    100% |
| apps/mail/migrations/**init**.py                                                                |        0 |       0 |    100% |
| apps/mail/models.py                                                                             |       43 |       5 |     88% |
| apps/mail/serializers.py                                                                        |       76 |      17 |     78% |
| apps/mail/services.py                                                                           |      232 |     136 |     41% |
| apps/mail/tests.py                                                                              |      336 |       0 |    100% |
| apps/mail/urls.py                                                                               |        6 |       1 |     83% |
| apps/mail/utils.py                                                                              |       27 |      21 |     22% |
| apps/mail/views.py                                                                              |      199 |      69 |     65% |
| apps/urls.py                                                                                    |        7 |       0 |    100% |
| apps/user/**init**.py                                                                           |        0 |       0 |    100% |
| apps/user/admin.py                                                                              |        5 |       0 |    100% |
| apps/user/apps.py                                                                               |        4 |       0 |    100% |
| apps/user/migrations/0001_initial.py                                                            |        7 |       0 |    100% |
| apps/user/migrations/0002_userprofile.py                                                        |        6 |       0 |    100% |
| apps/user/migrations/**init**.py                                                                |        0 |       0 |    100% |
| apps/user/models.py                                                                             |       43 |      15 |     65% |
| apps/user/serializers.py                                                                        |       23 |       0 |    100% |
| apps/user/services.py                                                                           |       32 |       6 |     81% |
| apps/user/tests.py                                                                              |      310 |       2 |     99% |
| apps/user/urls.py                                                                               |        4 |       0 |    100% |
| apps/user/utils.py                                                                              |       19 |       0 |    100% |
| apps/user/views.py                                                                              |       82 |       5 |     94% |
| config/**init**.py                                                                              |        0 |       0 |    100% |
| config/enums.py                                                                                 |        5 |       0 |    100% |
| config/settings/**init**.py                                                                     |        0 |       0 |    100% |
| config/settings/base.py                                                                         |       41 |       0 |    100% |
| config/settings/local.py                                                                        |        5 |       0 |    100% |
| config/urls.py                                                                                  |        3 |       0 |    100% |
| config/utils.py                                                                                 |       25 |       4 |     84% |
| manage.py                                                                                       |       11 |       2 |     82% |
| **TOTAL**                                                                                       | **3708** | **720** | **81%** |

**Notes**:
- JaCoCo coverage reports generated after every test run
- Coverage thresholds have been strictly enforced in CI from Iteration 3
- E2E tests validate critical user journeys end-to-end
- Performance tests (first sentence timing < 3s) included in NFR validation suite

## 3.3 Acceptance Testing (User Stories)

We will conduct UAT for five fixed stories. Each story was derived from the core functionalities of our application.

1. **Add contacts and groups with customizable prompt options**
    
    As a social user, I can save contacts by specifying their relationship with the recipient and assign them to groups, allowing them to set prompt options such as “direct,” “friendly,” and other tone preferences.
    
2. **View multiple reply options for a received email and choose one to send**
    
    As a user who finds writing replies bothersome, I can have the AI generate various reply options (e.g., positive, negative, neutral), and I can select one of them to send as my response.
    
3. **Apply AI suggestions for the next phrase during email writing**
    
    As a user who often gets stuck thinking about what to write next while composing an email, I can receive real-time AI suggestions for the next few words or phrases, and if I like one, I can apply it by simply swiping.
    
4. **Just Write down a rough draft and have the AI generate a fully polished, ready-to-send email**
    
    As a user who struggles to write formal emails when my thoughts aren’t organized, I can simply type out my rough ideas, and by using the AI Complete button, I can generate and send a fully polished email.
    
5. **Get analysis of attachments received from others**
    
    As a user who wants to quickly understand the key points of an attachment, I can view AI-generated analysis and summaries of the attached file and easily incorporate those insights into my email.
