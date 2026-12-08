# Phase 1 & 2: Foundation, Architecture and Message Collection

Part of the **Multi-channel AI Agent** project (n8n) built during the Big Brains AI Automation Internship.

## Phase 1: n8n Setup and Multi-channel Architecture

### Objective
Set up n8n and design the architecture that connects multiple communication channels to one centralized AI system using n8n.

### Fictional Business: EduNova Academy
An online education platform offering programming, AI and automation courses.

| # | Service | Price |
|---|---|---|
| 1 | Python Programming Course | $49 |
| 2 | AI & Automation (n8n) Course | $79 |
| 3 | Web Development Bootcamp | $99 |
| 4 | 1-on-1 Mentorship | $30/hour |
| 5 | Certificate Program | $20 |

Support hours: Mon-Sat, 9 AM - 6 PM

### Channels
| Channel | n8n Node | Note |
|---|---|---|
| Website Chat | Chat Trigger | Hosted chat |
| Email | Gmail Trigger | Polls every minute |
| WhatsApp | Webhook | Simulated with POST requests |

### Architecture
Website Chat / Email / WhatsApp → n8n Triggers → Normalize Data → Customer ID → AI Agent → Reply (same channel) → CRM Database

![Architecture](../docs/architecture.png)

### What I Built
- Created the n8n project **Multi-channel AI Agent** on n8n Cloud
- Built 3 independent test workflows, one per channel
- Merged them into one master intake workflow connected to Google Sheets (EduNova CRM)

---

## Phase 2: Multi-channel Message Collection

### Objective
Receive messages from every channel and convert each one into one standardized format.

### Standard Message Format
| Field | Description |
|---|---|
| `message_id` | Unique ID (channel prefix + timestamp + random) |
| `channel` | `whatsapp`, `email` or `website_chat` |
| `sender_id` | Phone, email or chat session ID |
| `name` | Sender name (when available) |
| `email` | Sender email (when available) |
| `phone` | Phone number (when available) |
| `message` | Message content |
| `timestamp` | Time received |

Message ID prefixes: `WA-` WhatsApp, `EM-` Email, `WC-` Website Chat
Example: `WA-20261201153045-k3x9ab`

### How Data Is Extracted
| Channel | Name | Email | Phone |
|---|---|---|---|
| WhatsApp | From payload | Regex from message text | From payload |
| Email | Parsed from `From` header | Parsed from `From` header | Empty |
| Website Chat | Regex ("I'm Sara...") | Regex from message text | Empty |

### Testing
Each channel was tested with **5 fictional customer messages (15 total)**. All messages were stored in Google Sheets with unique message IDs.

```bash
curl -X POST https://YOUR-N8N-URL/webhook/whatsapp-incoming \
  -H "Content-Type: application/json" \
  -d '{"from":"+923001111111","name":"Sara Khan","message":"What is the Python course fee?"}'
```

---

## Key Learnings
- Every channel sends data in a different format, so **normalization** is essential
- **Schema consistency**: all sources produce the same fields, even when some are empty
- Test URL vs Production URL in webhooks
- Regex for extracting email and name from free text
- Generating unique IDs with n8n expressions

## Files
- `workflows/` : exported n8n workflow JSON files
- `../screenshots/phase-1-2/` : executions, Google Sheet and extraction proofs

## Status
| Phase | Status |
|---|---|
| Phase 1 | ✅ Completed |
| Phase 2 | ✅ Completed |

Next: [Phase 3: Unified Customer Profile and CRM](../phase-3-unified-crm/)
