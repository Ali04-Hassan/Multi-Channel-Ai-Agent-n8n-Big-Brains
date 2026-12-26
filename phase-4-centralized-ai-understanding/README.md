# Phase 4: Centralized AI Understanding

Part of the **Multi-channel AI Agent** project built with **n8n** during the Big Brains AI Automation Internship.

> **One AI brain, not a separate chatbot for every channel.** Messages from WhatsApp, Email and Website Chat are converted into one standard format and analysed by the same AI with the same prompt, the same business knowledge and the same customer context.

---

## Table of Contents
1. [Objective](#objective)
2. [Architecture](#architecture)
3. [What Is New in This Phase](#what-is-new-in-this-phase)
4. [Tech Stack](#tech-stack)
5. [Workflow Nodes](#workflow-nodes)
6. [Standardized AI Input](#standardized-ai-input)
7. [System Prompt Design](#system-prompt-design)
8. [Intent Categories](#intent-categories)
9. [Structured JSON Output](#structured-json-output)
10. [Data Storage](#data-storage)
11. [Testing](#testing)
12. [Setup Guide](#setup-guide)
13. [Challenges and Solutions](#challenges-and-solutions)
14. [Key Learnings](#key-learnings)
15. [Limitations](#limitations)
16. [Repository Structure](#repository-structure)
17. [Security](#security)
18. [Status and Next Phase](#status-and-next-phase)

---

## Objective
Build one centralized AI processing system that understands customer messages regardless of where they originated, and returns a structured analysis that later phases can use to reply and route conversations.

Fictional business: **EduNova Academy**, an online education platform (Python, AI and Automation, Web Development, Mentorship, Certificates).

## Architecture

```mermaid
flowchart LR
    A[WhatsApp - Webhook] --> D[Edit Fields: normalize]
    B[Email - Gmail Trigger] --> D
    C[Website Chat - Chat Trigger] --> D
    D --> E[Normalized: customer_id]
    E --> F[Customers: create or update]
    F --> G[Get Previous Conversations]
    G --> H[Build AI Input]
    H --> I[AI Intent Analysis - LLM]
    I --> J[Parse AI JSON]
    J --> K[Save Conversation: intent + AI JSON]
```

## What Is New in This Phase
| Phase | Capability |
|---|---|
| 1-2 | Receive messages from 3 channels and normalize them |
| 3 | Unified customer profile and simulated CRM |
| **4** | **One AI that understands every message: intent, urgency, action, escalation** |

## Tech Stack
| Component | Tool |
|---|---|
| Automation | n8n (self-hosted with Docker) |
| LLM provider | Groq API (via the Groq Chat Model node) |
| LLM orchestration | n8n Basic LLM Chain |
| CRM database | Google Sheets (`Multi-channel AI CRM`) |
| Channels | Webhook (WhatsApp simulation), Gmail Trigger, Chat Trigger |

## Workflow Nodes
| Node | Purpose |
|---|---|
| Webhook, Gmail Trigger, Chat Trigger | Receive messages from the three channels |
| Edit Fields (x3) | Convert each channel into the standard format and extract name and email |
| Normalized | Generate a stable `customer_id` from email, phone or session ID |
| Customers | Create a new customer or update the existing one (Append or Update Row) |
| Get Previous Conversations | Fetch the customer's earlier messages for context |
| Build AI Input | Assemble the standardized AI input |
| AI Intent Analysis | Basic LLM Chain with the system prompt |
| Groq Chat Model | LLM connected to the chain |
| Parse AI JSON | Clean, validate and flatten the AI response (with a safe fallback) |
| Save Conversation | Store the message, intent and AI JSON in the Conversations tab |

## Standardized AI Input
Every channel produces the same input, so the AI processes all of them with identical logic:

```
CUSTOMER INFORMATION
Customer ID: CUST-sarakhangmailc
Name: Sara Khan
Email: sara.khan@gmail.com
Phone: Unknown

CHANNEL: whatsapp

PREVIOUS CONVERSATION (latest 5)
[website_chat] customer: do you offer a certificate?

CURRENT MESSAGE
How much is the AI and Automation course?
```

## System Prompt Design
The system prompt defines the model as the **central brain of a multi-channel business assistant** and includes:

- **Role:** multi-channel business assistant for EduNova Academy
- **Business knowledge:** services, prices and support hours
- **Task:** identify the intent, the preferred action and the important information
- **Rules:** use previous context for follow-ups, never invent facts, escalate angry or payment-related messages
- **Output contract:** return only valid JSON with fixed keys

## Intent Categories
`Product Inquiry` · `Pricing` · `Technical Support` · `Order Information` · `Complaint` · `Appointment` · `General Question` · `Human Assistance`

If the model returns anything outside this list, the parser falls back to `General Question`.

## Structured JSON Output
```json
{
  "intent": "Pricing",
  "urgency": "low",
  "required_information": [],
  "response_type": "answer",
  "needs_human": false,
  "preferred_action": "Provide the price of the AI & Automation course",
  "important_information": "Course: AI & Automation (n8n)"
}
```

| Field | Meaning |
|---|---|
| `intent` | One of the 8 intent categories |
| `urgency` | `low`, `medium` or `high` |
| `required_information` | Details still needed from the customer |
| `response_type` | `answer`, `ask_for_details`, `schedule_appointment` or `escalate` |
| `needs_human` | Human escalation required |
| `preferred_action` | What the customer wants done |
| `important_information` | Key details extracted from the message |

## Data Storage
The `Conversations` tab now stores the AI result for each message:

| Column | Value |
|---|---|
| `intent` | Detected intent (for example `Pricing`) |
| `response` | Full AI analysis as JSON |

## Testing
**Same question through all three channels** to verify that the AI uses the same logic:

> "How much is the AI & Automation course?"

| Channel | Detected intent | Needs human |
|---|---|---|
| WhatsApp | Pricing | false |
| Website Chat | Pricing | false |
| Email | Pricing | false |

**Escalation test:** "My payment failed and I am very angry" returns `Complaint` with `needs_human: true`.

Example WhatsApp test request (local n8n):
```bash
curl -X POST http://localhost:5678/webhook-test/whatsapp-incoming \
  -H "Content-Type: application/json" \
  -d @msg.json
```

Proof screenshots are available in [`docs/phase-4-proof-screenshots.pdf`](docs/phase-4-proof-screenshots.pdf).

## Setup Guide
1. Import `workflows/phase-4-centralized-ai-understanding-clean.json` in n8n (**Workflows, Import from file**).
2. Create a Google Sheet named **Multi-channel AI CRM** with the tabs below.
3. Create and select your own credentials: **Gmail**, **Google Sheets**, **Groq API**.
4. In the three Google Sheets nodes, select your own sheet.
5. Run **Execute workflow** and send a test message from any channel.

**Customers tab headers**
```
customer_id | name | email | phone | company | preferred_channel | first_interaction | last_interaction | customer_status
```
**Conversations tab headers**
```
conversation_id | customer_id | channel | message_id | message | sender_type | timestamp | intent | response
```

## Challenges and Solutions
| Challenge | Solution |
|---|---|
| Gemini free-tier quota errors | Switched to Groq as the LLM provider |
| LLM sometimes wraps JSON in markdown | Parser strips code fences and extracts the JSON object |
| Invalid or unexpected AI output | Safe fallback to `General Question` with `needs_human: true` |
| First-time customers have no history | Get Previous Conversations is set to always output data |
| `&` in a Windows CMD curl command broke the JSON | Send the payload from a JSON file with `-d @msg.json` |
| Inbox emails triggered the workflow | Restrict the Gmail Trigger with a sender filter |

## Key Learnings
- **One AI brain:** a single prompt and parser serve every channel
- **Prompt engineering:** a role, business knowledge, fixed intents and an output contract produce reliable results
- **Structured output:** JSON output with validation makes AI results usable by automation
- **Context matters:** previous conversations help the AI understand follow-up messages
- **Defensive design:** always handle malformed AI output

## Limitations
- The AI only **analyses** messages in this phase. It does not reply yet
- WhatsApp is simulated with a Webhook
- Conversation history uses the latest 5 messages
- Accuracy depends on the selected LLM model

## Repository Structure
```
phase-4-centralized-ai-understanding/
├── README.md
├── workflows/
│   └── phase-4-centralized-ai-understanding-clean.json
└── docs/
    └── phase-4-proof-screenshots.pdf
```

## Security
Credentials, API keys, Google Sheet IDs and instance details are **not included** in the exported workflow. Add your own credentials after importing.

## Status and Next Phase
✅ **Phase 4 completed**

Next: **Phase 5** will use these structured results to generate replies and route conversations.

Previous: [Phase 3: Unified Customer Profile and CRM](../phase-3-unified-crm/)
