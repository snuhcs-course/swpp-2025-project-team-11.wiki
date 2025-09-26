# Project: Xend



# 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2025-09-26 | Initial draft created |



# 2. Project Abstract

Xend is an AI-powered email drafting assistant designed to help users generate polite, context-aware, and relationship-sensitive emails with minimal effort. Traditional generative AI tools often produce mechanical or tone-inconsistent drafts, forcing users to revise multiple times. Xend addresses this challenge by combining contact management, relationship-based tone adaptation, and context retrieval through Retrieval-Augmented Generation (RAG). The system allows users to manage recipient groups, set communication rules and templates per group, and automatically adjust tone based on the relationship context. Core features include AI-generated drafts, template suggestions, real-time text recommendations, and attachment-aware drafting. Xend aims to simplify the email writing process for students, professionals, and everyday users who struggle with tone or format, ensuring that the final message is both efficient to produce and appropriate for the recipient.



# 3. Customer

- **General Audience**: Anyone who writes emails regularly and needs to ensure proper tone and formatting.
- **Specific Customers**:
    - Students writing to professors for academic requests.
    - Office workers replying to clients with professional tone.
    - Individuals maintaining polite communication in formal or semi-formal contexts.



# 4. Competitive Landscape

| Feature | Gmail Smart Compose | Copilot (outlook) | [Ellie.ai](http://ellie.ai/) | **Xend (Ours)** |
| --- | --- | --- | --- | --- |
| Relationship-based tone | X | X | X | O |
| Custom group rules/templates | X | X | X | O |
| Attachment-aware drafting | X | O | O | O |
| Real-time word/sentence suggestion | O (Supported in English and a few other languages, not Korean) | X | X | O (supports Korean)  |
| Conversation & approved-message retrieval | △ (limited to thread context) | O (via Microsoft Graph data grounding) | X | O |

# 5. Functional Requirements

## User Stories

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



# 6. Non-functional Requirements

- **Response Latency**: AI-generated drafts should be returned within 3 seconds.
- **Scalability**: The system should support at least 10,000 concurrent users.
- **Security**: All user data, including emails and attachments, will be encrypted at rest and in transit.
- **Reliability**: The system should have 99.9% uptime.



# 7. User Interface Requirements

## **Wireframes**