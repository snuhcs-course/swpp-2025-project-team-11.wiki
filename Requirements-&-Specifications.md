# Project: Xend

<img width="244" height="111" alt="xend" src="https://github.com/user-attachments/assets/01e7ec21-e9cf-4d8d-a9a8-89db2ea63f67" />


# 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2025-10-04 | Initial draft |
| 2.0 | 2025-12-07 | Final |

# 2. Project Abstract

**Xend** is an AI-powered email drafting assistant designed to help users generate polite, context-aware, and relationship-sensitive emails with minimal effort. Traditional generative AI tools often produce mechanical or tone-inconsistent drafts, forcing users to revise multiple times. Xend addresses this challenge by combining contact management, relationship-based tone adaptation, and context. The system allows users to manage recipient groups, set communication rules and templates per group, and automatically adjust tone based on the relationship context. Core features include AI-generated drafts, reusable templates, real-time writing suggestions, and attachment-aware drafting. **Xend** aims to simplify the email writing process for students, professionals, and everyday users who struggle with tone or format, ensuring that the final message is both efficient to produce and appropriate for the recipient.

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

Compared to other email-assist tools, Xend is designed to support relationship-aware drafting so users can produce polite, context-aligned emails with less manual editing. 

In the competitive landscape, tools such as Gmail Smart Compose, Outlook Copilot, and Ellie primarily focus on generic fluency or thread-level context; by contrast, Xend models recipient context more explicitly through contacts, groups, and configurable rules/templates, so tone and formality can be adjusted for professors, clients, or managers. The system also includes attachment-aware drafting, in which referenced files inform the draft to help reduce omissions. A retrieval step (conversation history and an approved-message library, when available) is used to encourage consistent phrasing across similar situations. In addition, Xend provides real-time word and sentence suggestions in the user’s language, and we plan recipient-aware translation so messages can be rendered in the recipient’s preferred language while maintaining appropriate tone. Overall, the goal is to streamline email composition and improve consistency without relying solely on ad-hoc edits.

# 5. Functional Requirements

## 5.1 User Stories

### User Story #1

As a **user composing an email**, I want to add and manage contacts and groups with customizable prompts and tone settings, so that the AI can generate email drafts that reflect appropriate communication styles for each recipient.

**User Acceptance Criteria #1**

**Scenario: When creating a new email to a manager group member, the system automatically applies the group’s polite tone and custom signature**

- **Given** that I added a contact or created a group and I set custom rules such as tone, writing style, or signature
- **When** I generate an email draft addressed to that contact or group
- **Then** the AI should automatically apply the defined rules and the draft should reflect the correct tone, structure, and signature.

### User Story #2

As a **user starting a new email**, I want the AI to generate multiple reply options when responding to an email, so that I can quickly select the most appropriate tone and content for the situation.

**User Acceptance Criteria #2**

**Scenario: When replying to a client inquiry, the system presents three reply variations—positive, neutral, and corrective—to choose from**

- **Given** that I received an email,
- **When** I click “Reply”,
- **Then** the AI should generate at least three different reply options and the options should represent different tones or positions and each option should accurately reflect the content of the original message.

### User Story #3

As a **user managing recipient groups**, I want the AI to provide next-phrase suggestions while I am writing an email, so that I can write more efficiently and maintain consistency in tone and clarity.

**User Acceptance Criteria #3**

**Scenario: While typing a progress report, the system suggests the next sentence based on the drafting context and tone**

- **Given** that I am typing in the email editor
- **When** the AI predicts a relevant next phrase
- **Then** the system should display the suggestion in real time and I should be able to accept, ignore, or modify the suggestion.

### User Story #4

As a user,
I want to enter a rough draft and have the AI refine it,
so that my email becomes clearer, more professional, and appropriately structured.

**User Acceptance Criteria #4**

**Scenario: After pasting a raw list of ideas, the system refines it into a polished and coherent email draft**

- **Given** that I have written a rough draft
- **When**  I request AI refinement
- **Then** the system should rewrite or organize the content And the resulting draft should maintain my original intent But improve structure, flow, tone, and clarity.


### User Story #5

As a user,
I want the AI to analyze attachments included in received emails,
so that I can understand and respond to key points without manually reviewing the entire document.

**User Acceptance Criteria #5**

**Scenario: When receiving a PDF contract from a partner, the system extracts key terms and includes them in the reply suggestion**

- **Given** that I received an email with an attachment (e.g., PDF contract)
- **When** I ask the AI to analyze the attachment
- **Then** the AI should extract key information from the file And provide a summary or highlight essential terms And incorporate the relevant points into any AI-generated reply draft.


## 5.2 Use Cases

### Use Case 1: Manage Contacts & Groups with Customizable Prompts

| Component | Description |
| --- | --- |
| **Goal** | Allow the user to add and manage contacts and groups, each with customizable prompt/tone rules |
| **Actor** | Logged-in user |
| **Pre-condition** | User is on the Contact/Group Management screen. |
| **Main Scenario** | 1) User opens the Contact/Group Management screen.2) User adds a new contact or creates a group.3) User enters required information (name, relationship type).4) User configures default prompt rules or tone for the contact/group.5) System saves the configuration.|
| **Extensions** | - - Missing required fields → System prevents saving and highlights missing data.- Save failure due to system error → System shows an error message and allows retry.|

### Use Case 2: View Multiple AI Reply Options for a Received Email

| Component | Description |
| --- | --- |
| **Goal** | Provide several AI-generated reply options based on the received email content.|
| **Actor** | Logged-in user |
| **Pre-condition** | User has opened a received email and clicked Reply.|
| **Main Scenario** | 1) User clicks Reply.2) System analyzes the email content.3) System generates 2–3 inline reply options (e.g., positive / neutral / firm).4) Options are displayed in the reply editor.5) User selects one option to insert it into the editor and continues editing.|
| **Extensions** | - AI generation failure → System shows error and user can retry or write manually.- User does not select any option → User writes their own reply normally.|

### Use Case 3: AI Next-Phrase Suggestions During Writing

| Component | Description |
| --- | --- |
| **Goal** | Provide AI-generated next-phrase suggestions during email drafting to improve writing speed and consistency. |
| **Actor** | Logged-in user |
| **Pre-condition** | User is actively typing in the email editor. |
| **Main Scenario** | 1) User begins typing an email.2) When the user pauses, the system analyzes the written text.3) System displays a suggested next phrase inline.4) User accepts the suggestion (e.g., via a keypress) or ignores it.5) Suggestions update continuously as the user writes.|
| **Extensions** | - AI service error → Suggestions temporarily disabled with an error indicator.- User disables autocomplete → Suggestion feature stops functioning. |

### Use Case 4: Refine a Rough Draft Into a Polished Email

| Component | Description |
| --- | --- |
| **Goal** | Transform a user’s rough draft into a refined, professional-quality email. |
| **Actor** | Logged-in user |
| **Pre-condition** |A rough draft exists in the editor. |
| **Main Scenario** | 1) User writes a rough draft.2) User clicks Refine.3) System sends the draft to AI for rewriting.4) AI returns an improved, polished version.5) System replaces or displays the refined draft in the editor.6) User reviews and edits before sending. |
| **Extensions** | - AI generation failure → System shows error and preserves the original draft.- User dislikes results → User regenerates or edits manually.|

### Use Case 5: Analyze Attachments in Received Emails

| Component | Description |
| --- | --- |
| **Goal** | Provide automated analysis and key-point extraction from attachments (e.g., PDFs).|
| **Actor** | Logged-in user |
| **Pre-condition** | User opened an email with one or more attachments. |
| **Main Scenario** |1) User opens an email with an attachment.2) User selects Analyze Attachment, or system triggers analysis when generating a reply.3) System sends the attachment to AI for extraction/summary.4) AI returns key points or insights.5) System displays the summary and uses it in reply suggestions when applicable.|
| **Extensions** | - Unsupported or corrupted file → System shows “Unable to analyze this attachment.”- AI returns insufficient information → System displays a generic note and proceeds without attachment-based reply enhancements.|

# 6. Non-functional Requirements

| **Non-functional Requirement** | Domain | Description |
| --- | --- | --- |
| **Draft Generation Latency** | AI Generation | When the user clicks **Generate**, the system must begin streaming the first sentence of the AI-generated draft within **1–2 seconds** to provide immediate feedback. The full draft must be completed within an average of **6 seconds**, and performance should remain stable under load, meeting **P95 ≤ 9 seconds**. If latency exceeds thresholds, the system must display a loading indicator and avoid blocking user interactions. |
| **Real-time Suggestion Latency** | AI Autocomplete | During email writing, real-time next-phrase suggestions must appear within **0.7 seconds** after the user pauses typing. This latency requirement ensures natural writing flow and prevents disruption to the user’s drafting experience. Suggestions must refresh dynamically as the user continues typing. |
| **Security & PII Masking** | Data Protection | All client–server communication must use **HTTPS (TLS 1.2+)**. User authentication must follow secure OAuth-based methods without storing passwords locally. Before sending prompts to the AI model, the system must automatically mask PII (email addresses, phone numbers, national IDs, etc.) using regex-driven sanitization. After receiving the AI output, the system must unmask PII appropriately while preventing data leakage in logs or third-party systems. |
| **Reliability & Error Handling** | Service Quality | The system must remain functional during network delays, AI timeouts, or partial service degradation. When failures occur, the UI must clearly show the status (e.g., “Generating…”, “Temporary issue, please retry”). User-generated content (drafts, notes, replies) must never be lost due to AI or network failures. The system should gracefully handle retry attempts without duplicating operations. |
| **Maintainability** | Development & Operations | All configurable items—prompt rules, tone rules, contact/group configurations, and AI parameters—must be stored in the database and changeable without code modification or redeployment. System architecture must support plug-and-play replacement of AI models, allowing upgrades (e.g., selecting different model providers) with minimal code changes. Codebase should follow modular and layered design for maintainability and team scalability. |
| **Attachment Processing Performance** | AI Processing | When analyzing attachments such as PDFs, the system must extract key points within **4–8 seconds**, depending on file size and complexity. If processing exceeds timeout limits, the system must notify the user and provide a fallback message (e.g., “Unable to analyze this attachment”). Partial results must be preserved and shown when possible. |
| **User Experience Consistency** | UX Quality | All AI-generated drafts, replies, and suggestions must adhere to the user-defined tone rules (group-level or individual-level). AI output should remain consistent in politeness, formality, and structure. Variation between AI generations should be controlled to ensure predictability and minimize user re-editing workload. |
| **Scalability** | Infrastructure | The system must handle concurrent AI requests from multiple users while maintaining performance within defined latency thresholds. Horizontal scaling must be supported for both application servers and AI inference services. Queueing and load-balancing strategies must prevent system overload during peak usage. |
| **System Availability** | Uptime | The system should maintain **99% availability** during business hours. Scheduled maintenance windows must be published in advance, and unexpected downtime should present a clear status message to users. |
| **Logging & Observability** | Operations | The system must record errors, latency metrics, and AI-response issues using structured logs. Logs should exclude PII and be compatible with monitoring tools such as CloudWatch, Datadog, or ELK. Clear observability must support rapid troubleshooting. |

# 7. User Interface Requirements

## 7.1 Workflow
![Group 1](https://github.com/user-attachments/assets/8585237c-1cd7-4dd2-a43c-b0f91984a8e4)

## 7.2 Views
### 7.2.1 Login
<img width="360" height="800" alt="Xend Login Screen" src="https://github.com/user-attachments/assets/1765289a-3a16-43c6-a5f0-28aca4cfc4b8" />

### 7.2.2 Mail List
<img width="360" height="800" alt="Xend Mail List Screen" src="https://github.com/user-attachments/assets/021052e4-34ec-4bae-ae33-26a6330a437c" />

### 7.2.3 Mail Compose(Draft Generation, Live Recommendation)
<p>
  <img width="360" height="800" alt="Xend Mail Compose(Draft Generation)" src="https://github.com/user-attachments/assets/c88577e0-5969-4713-b98e-aab34c8be533" />
  <img width="360" height="800" alt="Xend Mail Compose(Live Recommendation)" src="https://github.com/user-attachments/assets/c883590f-102b-492d-b127-9a51848f6828" />
</p>

### 7.2.4 Custom Template Library
<img width="360" height="800" alt="Xend Template Library" src="https://github.com/user-attachments/assets/532af78e-dd98-462f-9e72-c34e4a483f0a" />

### 7.2.5 AI-generated Reply Options
<img width="360" height="800" alt="Xend Improved Reply Options" src="https://github.com/user-attachments/assets/6cff6184-415f-4d1b-824d-e41d7fe66538" />

### 7.2.6 Mail Reply
<img width="360" height="800" alt="Xend Direct Compose with Context" src="https://github.com/user-attachments/assets/0839fa55-6e71-4cbd-893a-66c1975a02c2" />

### 7.2.7 AI Attachment Analysis
<img width="360" height="800" alt="Xend AI Analysis Popup" src="https://github.com/user-attachments/assets/d5fbdf2b-97cc-4112-919e-8f48dc9612e1" />

### 7.2.8 Contact List
<p>
  <img width="360" height="800" alt="Xend Contacts Screen" src="https://github.com/user-attachments/assets/5ecea091-bc47-451a-8aa9-2133d8cb6549" />
  <img width="360" height="800" alt="Xend Contacts Screen2" src="https://github.com/user-attachments/assets/692df1bb-2470-4e32-a142-f460f82162dd" />
</p>

### 7.2.9 Group Management
<img width="360" height="800" alt="Xend Group Detail Screen" src="https://github.com/user-attachments/assets/68e9f096-82ae-4792-8613-114183417018" />

### 7.2.10 Contact Management
<img width="360" height="800" alt="Xend Contact Detail Screen" src="https://github.com/user-attachments/assets/65e60d05-17d5-4fe5-b7fd-2ffe9dd2542b" />

### 7.2.11 Profile Info Management
<img width="360" height="800" alt="Xend User Profile Screen" src="https://github.com/user-attachments/assets/ef04dcc0-53fb-45c2-b09e-165e8f0f7c28" />
