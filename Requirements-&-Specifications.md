# Project: Xend

<img width="244" height="111" alt="xend" src="https://github.com/user-attachments/assets/01e7ec21-e9cf-4d8d-a9a8-89db2ea63f67" />


# 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2025-10-04 | Initial draft |

# 2. Project Abstract

**Xend** is an AI-powered email drafting assistant designed to help users generate polite, context-aware, and relationship-sensitive emails with minimal effort. Traditional generative AI tools often produce mechanical or tone-inconsistent drafts, forcing users to revise multiple times. Xend addresses this challenge by combining contact management, relationship-based tone adaptation, and context retrieval through Retrieval-Augmented Generation (RAG). The system allows users to manage recipient groups, set communication rules and templates per group, and automatically adjust tone based on the relationship context. Core features include AI-generated drafts, reusable templates, real-time writing suggestions, and attachment-aware drafting. **Xend** aims to simplify the email writing process for students, professionals, and everyday users who struggle with tone or format, ensuring that the final message is both efficient to produce and appropriate for the recipient.

# 3. Customer

Xend supports users who write emails and need appropriate tone, clarity, and formatting.

Specifically, our primary user groups are:

- Students emailing professors for academic requests (extensions, recommendations, clarifications).
- Professionals replying to clients with a polished, on-brand tone.
- Individuals who need courteous communication in formal or semi-formal settings.

# 4. Competitive Landscape

| Feature | Gmail Smart Compose | Copilot (outlook) | Ellie.ai | **Xend (Ours)** |
| --- | --- | --- | --- | --- |
| Relationship-based tone | X | X | X | O |
| Custom group rules/templates | X | X | X | O |
| Attachment-aware drafting | X | O | O | O |
| Real-time word/sentence suggestion | O (Supported in English and a few other languages, not Korean) | X | X | O (supports Korean) |
| Conversation & approved-message retrieval | △ (limited to thread context) | O (via Microsoft Graph data grounding) | X | O |

Compared to other email-assist tools, Xend is designed to support relationship-aware drafting so users can produce polite, context-aligned emails with less manual editing. 

In the competitive landscape, tools such as Gmail Smart Compose, Outlook Copilot, and Ellie primarily focus on generic fluency or thread-level context; by contrast, Xend models recipient context more explicitly through contacts, groups, and configurable rules/templates, so tone and formality can be adjusted for professors, clients, or managers. The system also includes attachment-aware drafting, in which referenced files inform the draft to help reduce omissions. A retrieval step (conversation history and an approved-message library, when available) is used to encourage consistent phrasing across similar situations. In addition, Xend provides real-time word and sentence suggestions in the user’s language, and we plan recipient-aware translation so messages can be rendered in the recipient’s preferred language while maintaining appropriate tone. Overall, the goal is to streamline email composition and improve consistency without relying solely on ad-hoc edits.

# 5. Functional Requirements

## 5.1 User Stories

### User Story #1

As a **user composing an email**, I want to select a relationship group and a tone, so that the AI generates my email text in the appropriate style.

**User Acceptance Criteria #1**

**Scenario: AI should generate email text with the selected group and tone**

- **Given** that I am composing a new email and I have selected the recipient group “Manager” and the tone “Polite”,
- **When** I ask the AI to generate a draft,
- **Then** the generated email should use polite expressions and reflect the communication style appropriate for a manager.

### User Story #2

As a **user starting a new email**, I want to apply one of my saved “frequently used templates,” so that I can quickly start with my preferred structure.

**User Acceptance Criteria #2**

**Scenario: User can apply saved templates when starting a new email**

- **Given** that I have saved a template called “Weekly Report”,
- **When** I start a new email and select that template,
- **Then** the draft should include the structure and content of the “Weekly Report” template.

### User Story #3

As a **user managing recipient groups**, I want to set custom rules and templates for each group, so that emails to that group always follow the proper format and tone.

**User Acceptance Criteria #3**

**Scenario: Group rules are automatically applied to new emails**

- **Given** that I created a group called “Clients” and set its default tone to “Formal” and applied a custom signature,
- **When** I start composing an email to that group,
- **Then** the draft should automatically apply the “Formal” tone and include the custom signature.

### User Story #4

As an **office worker replying to a client**, I want multiple AI-generated reply options (e.g., positive, neutral, negative), so that I can quickly choose or adjust an appropriate response.

**User Acceptance Criteria #4**

**Scenario: AI generates multiple reply candidates for a received email**

- **Given** that I have received an email from a client,
- **When** I click “Reply”,
- **Then** at least three reply options (positive, neutral, negative) should be displayed for me to choose from.

### User Story #5

As a **user replying to an email with attachments**, I want the AI to reflect attachment content in the suggested reply, so that my response is accurate and context-aware.

**User Acceptance Criteria #5**

**Scenario: AI includes attachment content in email suggestions**

- **Given** that the received email has a PDF contract attached,
- **When** I ask the AI to generate a reply,
- **Then** the suggested reply should reference key points from the attached PDF contract.

### User Story #6

As a **user managing groups**, I want to set both group-level rules and individual-level overrides, so that group defaults apply but I can fine-tune rules for specific recipients.

**Acceptance Criteria #6**

- **Given** that a group "Professors" has tone set to "Formal",
- **And** I set Professor Kim’s individual tone to "Very Formal",
- **When** I generate an email to Professor Kim,
- **Then** the AI should prioritize the individual rule over the group default.

## 5.2 Use Cases

### Use Case 1: Sign in with Google & Connect Gmail

| Component | Description |
| --- | --- |
| **Goal** | Allow users to sign in with Google and grant Gmail access to the app. |
| **Actor** | User (new or returning) |
| **Pre-condition** | User is on the login page. |
| **Main Scenario** | 1) User clicks “Sign in with Google.”2) System redirects to Google OAuth consent screen (Gmail scopes).3) User reviews and grants permissions.4) System receives tokens and signs the user in.5) System stores tokens securely and confirms Gmail is connected. |
| **Extensions** | - If OAuth fails or user denies permissions, show an error and allow retry.- If token exchange fails, prompt the user to try again. |

### Use Case 2: Compose New Email with AI (Group & Tone)

| Component | Description |
| --- | --- |
| **Goal** | Help the user generate a context-appropriate draft based on relationship group and tone. |
| **Actor** | Logged-in user |
| **Pre-condition** | User is on the “Compose” screen; at least one recipient is selected. |
| **Main Scenario** | 1) User selects a recipient group and tone (e.g., “Manager” + “Polite”).2) (Optional) User types a short note or rough outline.3) User presses Generate Draft.4) System composes prompt with group rules, tone, and user input, then calls AI.5) Draft appears in the editor and remains fully editable. |
| **Extensions** | - If AI service is unavailable, inform the user and allow manual writing or retry.- If the draft is unsatisfactory, the user can edit directly or regenerate. |

### Use Case 3: Apply a Saved Template

| Component | Description |
| --- | --- |
| **Goal** | Let users quickly start from a frequently used email structure. |
| **Actor** | Logged-in user |
| **Pre-condition** | User has at least one saved template. |
| **Main Scenario** | 1) User starts a new email.2) User clicks Apply Template.3) System shows the list of saved templates (e.g., “Weekly Report”).4) User selects a template.5) The editor is populated with the template content/structure. |
| **Extensions** | - If no template exists, prompt the user to create one. |

### Use Case 4: Reply Compose with Inline AI Options

| Component | Description |
| --- | --- |
| **Goal** | Provide multiple AI-generated reply options inline while the user is composing a reply. |
| **Actor** | Logged-in user |
| **Pre-condition** | User opened a received email and clicked Reply. Gmail is connected. |
| **Main Scenario** | 1) User opens the reply editor.2) System analyzes the incoming email (and attachments, if any).3) System displays 2–3 inline AI reply options (e.g., positive / neutral / firm).4) User can select an option to insert it into the editor or ignore all options and type manually.5) User edits as needed and sends the reply. |
| **Extensions** | - If attachments exist (e.g., a PDF contract), options should reference key points from the attachment summary.- If no suitable option is found, user continues manual typing or requests regeneration. |

### Use Case 5: Manage Recipient Groups & Rules

| Component | Description |
| --- | --- |
| **Goal** | Enable consistent tone/style by managing group-level rules and signatures (with per-contact overrides). |
| **Actor** | Logged-in user |
| **Pre-condition** | User is on Group Management. |
| **Main Scenario** | 1) User creates/edits a group (e.g., “Clients”).2) User sets default tone, signature, and optional prompt rules.3) (Optional) User sets per-contact overrides within the group.4) System saves the configuration.5) When composing/replying to contacts in that group, the system applies these defaults automatically. |
| **Extensions** | - Deleting a group removes its rules; contacts remain but fall back to app defaults.- If conflicting overrides exist, per-contact settings take precedence over group defaults. |

# 6. Non-functional Requirements

| **Non-functional** Requirement | Domain | Description |
| --- | --- | --- |
| Draft Generation Latency | AI Generation | After clicking “Generate,” the system must return a draft within an average of 6 seconds (P95 ≤ 9 seconds). The first sentence should appear within 1–2 seconds through streaming. |
| Realtime Suggestion Latency | AI Autocomplete | Real-time text suggestions must appear within 0.7 seconds after the user stops typing. |
| Security & PII Masking | Data Protection | All communication must use HTTPS. Authentication must rely solely on Google OAuth login, without storing or managing user passwords. Before and after LLM calls, personally identifiable information (PII) such as emails, phone numbers, or national IDs must be masked using regular expressions. |
| Reliability | Service Quality | In cases of network delay or model failure, the system must provide loading indicators and clear error messages so that users are aware of the current state. |
| Maintainability | Development & Operations | Prompt rules, templates, and group settings must be configurable via database without code changes. The architecture should allow easy replacement or upgrade of AI models, and the codebase should follow modular patterns to simplify future feature development. |

# 7. User Interface Requirements

## 7.1 Workflow
<img width="2560" height="4588" alt="Group 1" src="https://github.com/user-attachments/assets/f7b66395-a980-40fe-b221-c8a3828bd0b8" />

## 7.2 Views
### 7.2.1 Login
<img width="360" height="800" alt="Xend Login Screen" src="https://github.com/user-attachments/assets/b9eaa539-f718-420b-b322-ae0fee14b365" />

### 7.2.2 Mail List
<img width="360" height="800" alt="Xend Mail List Screen" src="https://github.com/user-attachments/assets/c8f7edfa-6514-4510-88a3-09994d276398" />

### 7.2.3 Mail Compose
<img width="360" height="800" alt="Xend Compose with Keyboard" src="https://github.com/user-attachments/assets/1f169267-1f21-4024-a533-eaf569f4d258" />

### 7.2.4 AI-generated Reply Options
<img width="360" height="800" alt="Xend Improved Reply Options" src="https://github.com/user-attachments/assets/ed902b8f-ee82-4497-a4a2-0588cd898c21" />

### 7.2.5 Custom Template Library
<img width="360" height="800" alt="Xend Template Library" src="https://github.com/user-attachments/assets/aecfea72-0892-4183-b943-9ad44c8de14c" />

### 7.2.6 Mail Reply
<img width="360" height="800" alt="Xend Direct Compose with Context" src="https://github.com/user-attachments/assets/e29c187e-516f-4be2-ae77-f2ff5b466531" />

### 7.2.7 Contact List
<img width="360" height="800" alt="Xend Contacts Screen" src="https://github.com/user-attachments/assets/ea1a3010-85fd-4149-b5be-22c8ca1a0593" />
<img width="360" height="800" alt="Xend Contacts Screen2" src="https://github.com/user-attachments/assets/27251716-a618-4e17-ab80-a8e86334cd9f" />

### 7.2.8 AI Attachment Analysis
<img width="360" height="800" alt="Xend AI Analysis Popup" src="https://github.com/user-attachments/assets/d60be45c-d7f7-415c-9d88-e727bd44d5be" />

### 7.2.9 Group Management
<img width="360" height="800" alt="Xend Group Detail Screen" src="https://github.com/user-attachments/assets/047afc69-1db5-48e4-ad2e-63df6e6e81f5" />



