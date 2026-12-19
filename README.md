# AI-Powered Lead Intake, Scoring & CRM Integration with n8n

An n8n automation project for a simulated dental clinic. It receives lead submissions through an authenticated Webhook, validates and stores the submitted information, uses Groq-hosted LLMs to qualify leads, synchronizes contacts with EspoCRM, and prepares follow-up emails for **human approval before sending**.

> **Project status:** Completed portfolio prototype. The end-to-end CRM integration and the test scenarios described below were tested with synthetic data. This project is not a production-ready patient-management system and does not make clinical decisions.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Features](#features)
- [Architecture](#architecture)
- [Workflows](#workflows)
- [Main Workflow Details](#main-workflow-details)
- [CRM Integration and Sub-workflow](#crm-integration-and-sub-workflow)
- [Branch Execution Order: Lesson from Test 3](#branch-execution-order-lesson-from-test-3)
- [Data Tables](#data-tables)
- [Testing](#testing)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Setup](#setup)
- [Security Notes](#security-notes)
- [Current Limitations](#current-limitations)
- [Repository Structure](#repository-structure)

## Problem Statement

A small dental clinic may receive inquiries through its website and need to validate them, understand how likely each person is to book an appointment, keep the contact information in a CRM, and decide which inquiries need follow-up.

Handling these steps manually can lead to missed or delayed follow-ups. This project automates the intake and qualification process, creates or reuses a contact in EspoCRM, and keeps email sending behind an explicit human approval step.

The CRM is used as the contact record system. n8n coordinates the workflow and integrations; it does not replace the CRM.

## Features

- Receive lead submissions through an HTTP `POST` Webhook protected by Header Auth.
- Normalize incoming name, email, phone, service, and message fields.
- Validate required lead information and store valid and invalid submissions separately.
- Notify the administrator through Telegram when a valid lead is received.
- Use Groq `openai/gpt-oss-120b` to summarize, score, and categorize a lead.
- Parse and validate the model's JSON response; preserve malformed or invalid AI output with `ai_status = needs_review`.
- Synchronize valid submissions with EspoCRM through a dedicated sub-workflow.
- Search for an existing CRM contact by email before creating a new record.
- Use Groq `openai/gpt-oss-20b` to prepare concise follow-up email drafts for high-priority leads.
- Ask a human reviewer for an explicit decision through Telegram before any automated email is sent.
- Send an approved email through Gmail and record the result in an n8n Data Table.
- Send a Telegram alert when an assigned workflow encounters an unhandled execution error.
- Include a form-based test workflow and a helper workflow that submits ten fictional leads sequentially.

## Architecture

```mermaid
flowchart TD
    A[External Form or Application] -->|HTTP POST + Header Auth| B[Main Webhook]
    B --> C[Normalize Lead Fields]
    C --> D{Lead Valid?}

    D -->|No| E[Mark Invalid and Record Reason]
    E --> F[Save to Leads Data Table]

    D -->|Yes| G[Mark Valid]
    G --> H[Save to Leads Data Table]
    H --> I[Telegram: New Lead Notification]
    D -->|Valid lead| J[Groq GPT-OSS 120B: Lead Scoring]
    J --> K[Parse and Validate AI JSON]

    K --> L[CRM Sub-workflow]
    L --> M{Contact Exists?}
    M -->|Yes| N[Return Existing Contact]
    M -->|No| O[Create Contact in EspoCRM]

    K --> P[Save AI Result]
    P --> Q{AI Status is ok and Score >= 7?}
    Q -->|No| R[End: No Automated Follow-up]
    Q -->|Yes| S[Groq GPT-OSS 20B: Email Draft]
    S --> T[Save Email Draft]
    T --> U[Telegram: Send and Wait for Human Approval]
    U --> V{Approved to Send?}
    V -->|Yes| W[Gmail: Send Approved Email]
    W --> X[Mark Email as Sent]
    V -->|No: Send Manually| Y[Record Manual Send Decision]

    Z[Unhandled Main Workflow Error] -.-> AA[Error Trigger Workflow]
    AA --> AB[Telegram Error Alert]

    AC[Test Form] --> AD[HTTP Request]
    AD --> B
    AE[Evaluation Helper] --> AF[HTTP Requests: 10 Fictional Leads]
    AF --> B
```

The CRM synchronization and AI-result/follow-up paths are separate branches from `Parse AI Output`. Their order on the n8n canvas matters; see [Branch Execution Order: Lesson from Test 3](#branch-execution-order-lesson-from-test-3).

## Workflows

| File | Purpose |
|---|---|
| `workflows/01-main-workflow.json` | Main lead intake, validation, AI qualification, CRM synchronization, Telegram approval, and Gmail sending. |
| `workflows/02-crm-sub-workflow.json` | Reusable CRM sub-workflow that searches EspoCRM by email and creates a contact when no match is found. |
| `workflows/03-error-workflow.json` | Receives unhandled workflow errors and sends a Telegram alert. |
| `workflows/04-test-form-workflow.json` | Provides a form for submitting individual test leads to the main Webhook. |
| `workflows/05-evaluation-workflow.json` | Sends ten fictional test leads to the main Webhook sequentially, with an eight-second interval. |

All exported workflows are inactive and have environment-specific credential references and private values removed or replaced with placeholders. Configure them before activation.

## Main Workflow Details

### 1. Lead intake and validation

- `Webhook - Receive Lead` accepts HTTP `POST` requests on the path `lead-ai-crm` and uses Header Auth.
- The expected JSON payload contains `name`, `email`, `phone`, `service`, and `message`.
- `Edit Fields - Clean Data` trims text fields, converts email addresses to lowercase, removes non-digit characters from phone numbers while preserving a leading `+`, and adds a timestamp.
- `IF - Is Lead Valid?` checks that the name is not empty, the email contains `@`, and the normalized phone number has at least seven digits.
- Valid submissions are stored in the `Leads` Data Table with `status = new` and produce an initial Telegram notification.
- Invalid submissions are stored in the same table with `status = invalid` and a human-readable `reason`. They do not continue to AI qualification or CRM synchronization.

These are basic input checks. They do not verify that an email address or phone number exists or belongs to the person submitting the form.

### 2. AI lead qualification

The first LLM chain sends the lead's name, requested service, and message to Groq `openai/gpt-oss-120b`. It requests a JSON object with:

- `summary`: one or two concise sentences.
- `score`: an integer from 1 to 10.
- `category`: `hot`, `warm`, or `cold`.
- `reason`: one short sentence.

The prompt uses these score bands: `cold` (1–3), `warm` (5–7), and `hot` (8–10). The workflow then parses and validates the response. Valid results receive `ai_status = ok`. Missing, malformed, or out-of-range values are retained with `ai_status = needs_review`, along with `ai_raw` and `ai_error`, instead of stopping the workflow because of an AI-formatting problem.

The high-priority condition is based on both `ai_status = ok` and `score >= 7`. Therefore, a score of 7 also enters the high-priority follow-up path, even though the prompt places 7 in the `warm` score band. Priority routing is based on the numeric threshold, not on the category label alone.

### 3. Follow-up email drafting

For high-priority leads, a second LLM chain uses Groq `openai/gpt-oss-20b` to write a short English follow-up email draft. The prompt instructs the model to use only the supplied facts, avoid inventing prices or appointment availability, and avoid medical diagnoses or treatment promises.

The draft is saved in `AI_Lead_Scoring` before it is sent to Telegram for review.

### 4. Human approval and email sending

The workflow sends the lead details and draft to Telegram using `Send and Wait for Response` with two choices:

- **Approve & Send Email:** the workflow prepares the recipient, subject, and body, sends the email through Gmail, and records `email_status = sent` plus `email_sent_at`.
- **I'll Send It Myself:** the workflow records `email_status = manual_send` and the reviewer's response details. It does not send an automated email.

No email is sent by the workflow unless the reviewer explicitly selects the approval option. Review the recipient and draft before approving.

## CRM Integration and Sub-workflow

The main workflow calls `CRM - Find or Create Contact` after AI output parsing. CRM logic is kept in a dedicated sub-workflow so the main workflow remains focused on lead intake, qualification, and follow-up.

### Input fields

The main workflow passes these fields to the CRM sub-workflow:

- `email`
- `firstName`
- `lastName`
- `phoneNumber`
- `leadScore`
- `leadCategory`
- `service`

### Processing

1. Normalize the email to lowercase and trim surrounding whitespace. Trim the name and phone fields.
2. Validate the required CRM fields (`email`, `lastName`, and `phoneNumber`). Invalid input returns `crmStatus = invalid_input` and does not call EspoCRM.
3. Search EspoCRM for a contact whose `emailAddress` matches the normalized email.
4. If a match exists, return its contact ID and `crmStatus = already_exists`; do not create another contact.
5. If no match exists, create a contact with the available name, email, phone number, and a description containing the lead score, category, and requested service. Return `crmStatus = created` and the new contact ID.

The sub-workflow returns a status (`created`, `already_exists`, or `invalid_input`) and the related `contactId` where available.

The current implementation uses email as its duplicate-matching criterion. Existing contacts are returned, not updated. This is a simple create-or-reuse integration, not a full CRM lifecycle or contact-update system.

The main workflow calls the CRM sub-workflow for every lead that passes the main intake validation and reaches AI output parsing. The CRM branch receives the parsed lead data; the CRM sub-workflow also performs its own required-field validation before making API requests.

## Branch Execution Order: Lesson from Test 3

During integration testing, Test 3 exposed an execution-order issue rather than a faulty CRM API request.

In the initial canvas layout, the Telegram approval branch was positioned above the CRM branch. For high-priority leads, the Telegram `Send and Wait for Response` node paused that execution while waiting for a human decision. Because of the way the branches were ordered in this workflow, execution did not reach the CRM branch until the approval wait was resolved. As a result, a lead could remain absent from EspoCRM while its email draft was awaiting review.

The workflow was rearranged so the CRM branch is placed above the branch that contains the Telegram approval wait. With the workflow's configured execution order, CRM synchronization now runs first: it searches for an existing contact or creates one, then the execution proceeds to the AI-result and follow-up path that may wait for a human response.

This change follows the intended persistence rule: **record the lead in the CRM before waiting for a human decision or attempting email delivery.** CRM persistence should not be delayed by a pending Telegram approval or depend on whether an email is eventually sent. After the branch was reordered, Test 3 was repeated and the remaining integration tests also completed with the expected results.

This ordering ensures that a later pause in the approval branch does not delay a CRM operation that has already completed. It does not, by itself, make CRM API failures recoverable; unhandled errors are handled by the configured Error Workflow, and retry/recovery behavior can be extended separately.

## Data Tables

Create these two n8n Data Tables before running the main workflow.

### `Leads`

| Column | Type | Purpose |
|---|---|---|
| `created_at` | String | Submission timestamp. |
| `name` | String | Lead's full name. |
| `email` | String | Normalized email address. |
| `phone` | String | Normalized phone number. |
| `service` | String | Requested dental service. |
| `message` | String | Original message from the form. |
| `status` | String | `new` or `invalid`. |
| `reason` | String | Validation reason; empty for valid submissions. |

### `AI_Lead_Scoring`

| Column | Type | Purpose |
|---|---|---|
| `created_at` | String | Submission timestamp. |
| `name` | String | Lead's full name. |
| `email` | String | Lead's email address. |
| `phone` | String | Normalized phone number. |
| `service` | String | Requested dental service. |
| `message` | String | Original inquiry. |
| `ai_status` | String | `ok` or `needs_review`. |
| `summary` | String | AI-generated lead summary. |
| `score` | Number | AI booking-readiness score. |
| `category` | String | `hot`, `warm`, or `cold`. |
| `reason` | String | AI scoring rationale. |
| `ai_raw` | String | Raw AI response retained for review when parsing fails. |
| `ai_error` | String | Parsing or validation error details. |
| `email_draft` | String | Generated follow-up draft. |
| `email_status` | String | For example, `manual_send`, `approved_pending_send`, or `sent`. |
| `approved_by_id` | String | Telegram reviewer ID, when provided. |
| `approved_by_username` | String | Telegram reviewer username, when provided. |
| `approved_at` | String | Time of the review decision. |
| `email_sent_at` | String | Time the approved email was sent. |

The n8n Data Table also manages its own row metadata. Do not add duplicate system columns unless your n8n version explicitly requires them.

## Testing

The integration was tested locally using the form workflow and synthetic lead data. The scenarios below completed with their expected outcomes:

| Test scenario | Expected result | Result |
|---|---|---|
| New lead with a unique email | Create a new EspoCRM contact and return `crmStatus = created`. | Passed |
| Existing email submitted again | Return the existing contact and skip contact creation. | Passed |
| Low-priority lead | Save lead and AI result; create/reuse CRM contact; do not enter the high-priority email approval path. | Passed |
| High-priority lead | Create/reuse CRM contact before Telegram waits for human approval; choosing the manual-send option does not send an automated email. | Passed |
| Invalid lead submission | Save as invalid in `Leads`; do not continue to AI qualification or CRM. | Passed |
| CRM branch order regression check | Verify that CRM synchronization completes before the Telegram approval wait. | Passed |

The separate evaluation helper creates ten fictional leads and sends them one at a time with an eight-second delay. It is a **submission helper**, not an automated scoring benchmark: review the resulting workflow executions and `AI_Lead_Scoring` records separately. The test addresses use `example.com` and are intended only for testing.

## Requirements

- Self-hosted n8n. The workflows were developed in an n8n `2.45.4` environment; node behavior and labels may vary in other versions.
- EspoCRM instance with an API user allowed to read and create contacts.
- Groq API account and credentials for the two Chat Model nodes.
- Telegram bot and destination chat for lead notifications, human approval, and error alerts.
- Gmail OAuth2 credentials for approved email sending.
- n8n Data Tables named `Leads` and `AI_Lead_Scoring` with the columns listed above.
- Header Auth credential for the main Webhook and its test clients.
- Header Auth API-key credential for EspoCRM.
- A reachable HTTPS n8n address when using the production Webhook or Telegram approval callbacks.

## Setup

1. **Prepare the services.** Start n8n and EspoCRM. Make sure the n8n environment can reach the EspoCRM API. The exported CRM nodes use `http://host.docker.internal:8080/api/v1/Contact`, which matches the local Docker setup used for this project. Change this URL in both CRM HTTP Request nodes if your EspoCRM host or port is different.
2. **Create the Data Tables.** Create `Leads` and `AI_Lead_Scoring` using the schemas in the [Data Tables](#data-tables) section.
3. **Import the CRM sub-workflow first.** Import `CRM - Find or Create Contact`. In both EspoCRM HTTP Request nodes, select a Header Auth credential that sends the API key in the `X-Api-Key` header. Use an EspoCRM API user with the required contact read/create permissions.
4. **Import the Main Workflow.** Configure the Webhook's Header Auth credential. Select your Groq credentials in both Groq Chat Model nodes, Telegram credentials in both Telegram nodes, and Gmail OAuth2 in `Gmail - Send Approved Email`.
5. **Reconnect the sub-workflow.** The public export intentionally has no instance-specific sub-workflow ID. Open the `CRM - Find or Create Contact` Execute Sub-workflow node in Main Workflow and select the imported CRM sub-workflow. Confirm its input mappings are present.
6. **Configure Telegram destinations.** Replace `YOUR_TELEGRAM_CHAT_ID` in the relevant Telegram nodes with your own destination chat ID. Keep the Chat ID private; do not commit it to GitHub.
7. **Import and assign the Error Workflow.** Import `Lead Intake - Error Workflow (AI + CRM)`, configure its Telegram credential and Chat ID, then select it as the Error Workflow in the Main Workflow settings.
8. **Import the test form workflow.** In `HTTP Request - Send to Main Webhook`, replace `https://YOUR_N8N_DOMAIN/webhook/lead-ai-crm` with your own main Webhook Production URL and select the same Header Auth credential used by the Main Webhook.
9. **Optionally import the evaluation helper.** In `Send Lead to Main AI Webhook`, set the same Production URL and Header Auth credential. Keep this helper inactive; run it manually when needed.
10. **Test before activation.** Use fictional data. Verify the Main Workflow execution, both Data Tables, EspoCRM contact records, Telegram notifications, approval behavior, and Gmail sending. Activate the Main Workflow and form workflow only after configuration is complete.

> **Important:** all public workflow exports are inactive. The test form uses the production Webhook URL after configuration, so the Main Workflow must be active when you use that URL. Do not click **Approve & Send Email** during a test unless you intentionally want the configured Gmail account to send a message.

## Security Notes

- The public JSON exports do not contain API keys, OAuth secrets, Telegram bot tokens, personal Telegram Chat IDs, credential references, or the private ngrok domain used during development.
- Replace placeholders and select credentials inside n8n. Never paste secrets directly into workflow JSON or commit `.env` files, credential exports, database files, or n8n backups.
- Rotate any secret that may have appeared in an earlier local/test export before using the workflow again.
- Use synthetic data in tests, screenshots, and demonstrations. Do not send real patient or customer information to third-party AI services unless you have the required authorization, privacy safeguards, and provider terms in place.
- Human approval is a control in this prototype, not a substitute for reviewing the recipient and email content.
- Keep the main Webhook protected with Header Auth and use HTTPS for externally reachable endpoints.

## Current Limitations

- Lead validation is intentionally basic; it does not verify email or phone ownership.
- AI scoring is a heuristic estimate of booking readiness, not a clinical assessment or guarantee of conversion. The current prompt defines score bands for 1–3, 5–7, and 8–10; score 4 is not explicitly defined and should be clarified before expanding the evaluation set.
- CRM matching uses email. The sub-workflow returns an existing contact but does not update that contact's details.
- The search-then-create sequence is not an atomic database upsert. Simultaneous submissions for the same new email could still require stronger concurrency or uniqueness controls.
- The CRM API endpoint is environment-specific and may need to be changed for a different Docker or hosting setup.
- The Error Workflow sends an alert for unhandled failures; it does not provide a complete retry queue or automatic recovery mechanism.
- No production-grade patient-data compliance, access-control review, retention policy, or audit process is implemented.
- The evaluation helper submits fictional leads but does not automatically calculate category agreement or score accuracy.

## Screenshots

The screenshots below highlight the CRM integration added in this project. The AI scoring, Telegram approval, and Gmail workflow details that were already covered in the earlier portfolio projects are not repeated here.

### 1. Main Workflow Overview

![Main workflow overview](screenshots/01-main-workflow-overview.png)

The complete workflow layout, showing the existing lead-intake and AI qualification process alongside the new CRM synchronization branch.

### 2. CRM Integration in the Main Workflow

![CRM integration branch in the main workflow](screenshots/02-main-workflow-crm-integration.png)

A closer view of the `Parse AI Output` node and its two branches: CRM synchronization and AI-result storage/priority routing. The CRM branch is positioned to complete before the Telegram approval path can wait for a human response.

### 3. CRM Sub-workflow

![CRM find or create contact sub-workflow](screenshots/03-crm-sub-workflow.png)

The independent CRM module, including input normalization and validation, contact lookup by email, duplicate prevention, contact creation, and the result-return paths.

### 4. EspoCRM Contact Record

![Contact created in EspoCRM](screenshots/04-espocrm-contact-record.png)

An example contact created by the n8n CRM sub-workflow. The record shows the mapped contact details and the lead qualification information stored in its description. The displayed data is fictional test data.

## Repository Structure

```text
n8n-ai-lead-intake-crm-automation/
├── README.md
├── .gitignore
├── workflows/
│   ├── 01-main-workflow.json
│   ├── 02-crm-sub-workflow.json
│   ├── 03-error-workflow.json
│   ├── 04-test-form-workflow.json
│   └── 05-evaluation-workflow.json
└── screenshots/
    ├── 01-main-workflow-overview.png
    ├── 02-main-workflow-crm-integration.png
    ├── 03-crm-sub-workflow.png
    └── 04-espocrm-contact-record.png
```

## Demo Video

A short walkthrough of the completed project, covering AI-powered lead qualification, EspoCRM contact synchronization, and human-approved follow-ups.

[Watch the Project Demo (3:22)](https://youtu.be/sjZBb4ycAuE)
