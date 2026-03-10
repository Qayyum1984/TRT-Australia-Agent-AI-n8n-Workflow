# 🤖 TRT Australia Agent AI — n8n Workflow

An AI-powered email triage and auto-draft agent for **TRT Australia**. It processes inbound customer emails, looks up patient records in HubSpot, queries Notion knowledge bases, and generates personalised Gmail draft replies using GPT-5 via OpenRouter.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Flow Diagram](#flow-diagram)
- [Stages](#stages)
- [Node Reference](#node-reference)
- [Notion Knowledge Bases](#notion-knowledge-bases)
- [Credentials Required](#credentials-required)
- [Gmail Labels](#gmail-labels)
- [Known Issues](#known-issues)
- [Setup & Deployment](#setup--deployment)

---

## Overview

This workflow runs on a 1-minute poll cycle. When a new email arrives:

1. It checks if the sender is a bot/automated system — if so, the thread is trashed.
2. It looks up the sender in HubSpot CRM.
3. If the contact exists, it passes their full clinical record to an AI agent chain that queries up to 3 Notion knowledge bases.
4. The first agent that finds a relevant answer creates a personalised Gmail draft and labels the email for staff review.
5. Unknown contacts get a generic holding draft.

---

## Architecture

```
Gmail Trigger
    └── Get Full Message
            └── [AI] Check for Block Email (GPT-5)
                    ├── BLOCKED → Trash Thread
                    └── ALLOWED → Search HubSpot Contact
                                    ├── NOT FOUND → Generic Draft → Label
                                    └── FOUND → Get Contact → Extract Fields
                                                    └── [AI Agent 1] Blood Work KB
                                                            ├── Answer Found → Draft → Label
                                                            └── No Answer → [AI Agent 2] Trust & Legitimacy KB
                                                                            ├── Answer Found → Draft → Label
                                                                            └── No Answer → [AI Agent 3] Refund Policy
                                                                                            ├── Answer Found → Draft → Label
                                                                                            └── No Answer → (silent end)
```

---

## Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│  STAGE 1: INGESTION      STAGE 2: FILTER       STAGE 3: CRM LOOKUP  │
│  Gmail Trigger ──────► Check Block Email ──► Search HubSpot         │
│  Get a message           (GPT-5)               Switch (exists?)      │
└─────────────────────────────────────────────────────────────────────┘
                                                        │
                               ┌────────────────────────┤
                               │ Existing               │ New
                               ▼                        ▼
                        Get Contact             Generic Draft
                        Get Required Fields     Add Label → END
                               │
              ┌────────────────┘
              ▼
     STAGE 4: AI AGENT CHAIN
     ┌─────────────────────────────────────────────────────────┐
     │ Agent 1 (Blood Work KB)                                  │
     │   ├── Answer Found → Draft3 → Label → END               │
     │   └── No Answer ──►                                      │
     │         Agent 2 (Trust & Legitimacy KB)                  │
     │           ├── Answer Found → Draft4 → Label → END       │
     │           └── No Answer ──►                              │
     │                 Agent 3 (Refund Policy)                  │
     │                   ├── Answer Found → Draft5 → Label     │
     │                   └── No Answer → END (silent)           │
     └─────────────────────────────────────────────────────────┘
```

---

## Stages

### Stage 1 — Email Ingestion

| Node | Description |
|------|-------------|
| `Gmail Trigger` | Polls inbox every minute (`everyMinute`), `simple: false` for full headers |
| `Get a message` | Retrieves full message payload by ID (headers, body, labels, threadId) |

---

### Stage 2 — Bot / Spam Filter

The `Check for Block Email` agent (GPT-5) analyses the sender address and returns one of two exact strings:

- `Ignored – automated/system sender (added to blocklist).` → Thread is trashed
- `Allowed – human sender (proceed).` → Workflow continues

**Block rules:**

| Rule | Examples |
|------|----------|
| Always blocked | `path@imedical.com.au`, `noreply@notifications.hubspot.com`, `wordpress@trtaustralia.com`, `payments@trtaustralia.com` |
| Pattern blocked | Any address containing: `noreply`, `no-reply`, `notifications`, `mailer-daemon`, `automated`, `alerts`, `service` |
| System blocked | Pathology portals, HubSpot system emails, WordPress, Make/Zapier webhooks |

---

### Stage 3 — HubSpot Contact Lookup

Sender email is searched in HubSpot CRM. A `Switch` node branches on result:

| Branch | Action |
|--------|--------|
| **Existing Contact** | Fetch full record → Extract 16 clinical fields → proceed to AI agents |
| **Non-Existing Contact** | Create generic draft reply → Add label → End |

**Patient fields extracted from HubSpot and passed to AI agents:**

| Field | HubSpot Property | Format |
|-------|-----------------|--------|
| Email | `email` | string |
| Phone | `phone` | string |
| Date of Birth | `date_of_birth` | Unix epoch (ms) |
| Street Address | `address` | string |
| Suburb / State / Postcode | `suburb`, `state`, `zip` | string |
| Subscription Status | `subscription_status` | string |
| Subscription Start Date | `subscription_start_date` | Unix epoch (ms) |
| Subscription End Date | `subscription_end_date` | Unix epoch (ms) |
| Most Recent Blood Work | `most_recent_blood_work` | Unix epoch (ms) |
| Blood Work Due | `blood_work_due` | Unix epoch (ms) |
| Prescribed Medication | `prescribed_medication` | string |
| Dose Per Week | `dose_per_week` | string |
| Injection Frequency | `current_injection_frequency_per_week` | string |
| Medication Resupply Due | `medication_resupply_due` | Unix epoch (ms) |

---

### Stage 4 — AI Agent Chain

Three agents run sequentially. The first to return `"status": "Answer found"` triggers a draft; the chain stops.

| Agent | Knowledge Base | Database ID |
|-------|---------------|-------------|
| `AI Agent` | Blood Work KB (Private) | `21e96e2b-e5cd-809b-945a-caa4fd84f734` |
| `AI Agent1` | TRT Australia Legitimacy & Trust (Private) | `22196e2b-e5cd-804b-884b-c7ba97933ed8` |
| `AI Agent2` | TRT Australia Refund Policy | `22296e2b-e5cd-80a9-9f67-f60cd31bc969` |

Each agent uses:
- **Model:** GPT-5 via OpenRouter
- **Memory:** 4-message `Window Buffer Memory`
- **Tools:** `Search notion database` (keyword + tag filter) + `Search inside database record` (block content by page ID)

> **Note:** Agent 3 (Refund Policy) loads the full policy page as plain text via `Get many child blocks` → `Code3` and injects it directly into the system prompt, in addition to having search tools available.

**Agent output format (JSON):**
```json
{
  "status": "Answer found",
  "reply": "Human-readable response to the customer..."
}
```

---

### Stage 5 — Draft Creation & Labelling

When an answer is found, a Gmail draft is created in the original thread:

```
Hi {sender name},

{reply}

Best Regards,
TRT Australia
```

The original message is then labelled for staff review.

---

## Node Reference

<details>
<summary>Click to expand full node list (55 nodes)</summary>

| Node | Type | Purpose |
|------|------|---------|
| `Gmail Trigger` | Gmail Trigger | Polls inbox every minute |
| `Get a message` | Gmail | Fetches full message by ID |
| `Check for Block Email` | AI Agent (GPT-5) | Determines if sender is automated/blocked |
| `OpenRouter Chat Model3` | LLM | GPT-5 for block-check agent |
| `If` | If | Routes: Allowed → continue, Blocked → trash |
| `Trash a thread` | Gmail | Deletes thread for blocked senders |
| `Search contacts1` | HubSpot | Searches CRM by sender email |
| `Switch` | Switch | Branches on whether contact exists |
| `Get a contact` | HubSpot | Fetches full contact record by ID |
| `Get Required Fields` | Set | Extracts 14 clinical fields from HubSpot |
| `Create a draft` | Gmail | Generic draft for unknown contacts |
| `Add label to message` | Gmail | Labels message (`Label_4384287532343885146`) |
| `Get database details` | Notion | Fetches Blood Work KB metadata |
| `workflow vars` | Set | Stores databaseName and databaseId for Agent 1 |
| `format input for agent` | Set | Prepares sessionId, emailbody, action for Agent 1 |
| `AI Agent` | AI Agent (GPT-5) | Queries Blood Work KB with patient context |
| `OpenRouter Chat Model` | LLM | GPT-5 for AI Agent |
| `Window Buffer Memory` | Memory | 4-message context for AI Agent |
| `Search notion database` | HTTP Tool | Keyword/tag search on Blood Work KB |
| `Search inside database record` | HTTP Tool | Fetches Notion page block content |
| `Code` | Code | Parses JSON output from AI Agent |
| `If1` | If | Routes on status from Agent 1 |
| `Edit Fields` | Set | Extracts clean reply from Agent 1 |
| `Create a draft3` | Gmail | Draft reply from Agent 1 |
| `Add label to message1` | Gmail | Labels message after Agent 1 draft |
| `Get database details1` | Notion | Fetches Legitimacy & Trust DB metadata |
| `workflow vars1` | Set | Stores vars for Agent 2 |
| `format input for agent1` | Set | Prepares input for Agent 2 |
| `AI Agent1` | AI Agent (GPT-5) | Queries Trust & Legitimacy KB |
| `OpenRouter Chat Model1` | LLM | GPT-5 for AI Agent1 |
| `Window Buffer Memory1` | Memory | 4-message context for AI Agent1 |
| `Search notion database1` | HTTP Tool | Keyword/tag search on Trust KB |
| `Search inside database record1` | HTTP Tool | Fetches page blocks from Trust KB |
| `Code1` | Code | Parses JSON from Agent 2 |
| `If2` | If | Routes on status from Agent 2 |
| `Edit Fields1` | Set | Extracts reply from Agent 2 |
| `Create a draft4` | Gmail | Draft reply from Agent 2 |
| `Add label to message2` | Gmail | Labels message after Agent 2 draft |
| `Get many child blocks` | Notion | Loads all blocks from Refund Policy page |
| `Code3` | Code | Concatenates block text into fullText string |
| `workflow vars2` | Set | Stores Refund Policy DB name and ID |
| `format input for agent2` | Set | Prepares input for Agent 3 |
| `AI Agent2` | AI Agent | Queries Refund Policy context |
| `OpenRouter Chat Model2` | LLM | Default model for AI Agent2 |
| `Window Buffer Memory2` | Memory | 4-message context for AI Agent2 |
| `Search notion database2` | HTTP Tool | Keyword/tag search on Refund Policy DB |
| `Search inside database record2` | HTTP Tool | Fetches page blocks from Refund Policy DB |
| `Code2` | Code | Parses JSON from Agent 3 |
| `If3` | If | Routes on status from Agent 3 |
| `Edit Fields2` | Set | Extracts reply from Agent 3 |
| `Create a draft5` | Gmail | Draft reply from Agent 3 |
| `Add label to message3` | Gmail | Labels message after Agent 3 draft |

</details>

---

## Notion Knowledge Bases

| Database | ID | Schema | Topics |
|----------|----|--------|--------|
| Blood Work KB (Private) | `21e96e2b-e5cd-809b-945a-caa4fd84f734` | `question`, `answer`, `tags`, `updated_at` | Blood work ordering, iMedical, referrals, 8-week protocol |
| Legitimacy & Trust (Private) | `22196e2b-e5cd-804b-884b-c7ba97933ed8` | `question`, `answer`, `tags`, `updated_at` | Clinic credentials, doctor qualifications, safety |
| Refund Policy | `22296e2b-e5cd-80a9-9f67-f60cd31bc969` | `Page` (title), `Tags`, `Last edited time` | Refunds, chargebacks, disputes, non-refundable items |

---

## Credentials Required

| Service | Credential Name | Used By |
|---------|----------------|---------|
| Gmail OAuth2 | `Muhammad Email` | Gmail Trigger, Get a message, all draft/label/trash nodes |
| OpenRouter API | `TRT Official` | OpenRouter Chat Model, Model1, Model3 (GPT-5) |
| OpenRouter API | `OpenRouter account 2` | OpenRouter Chat Model2 (AI Agent2) |
| Notion API | `Notion account 3` | All Notion nodes |
| HubSpot OAuth2 | `TRT Official` | Search contacts1, Get a contact |

---

## Gmail Labels

| Label ID | Applied By | Meaning |
|----------|-----------|---------|
| `Label_4384287532343885146` | `Add label to message` | Generic draft created (unknown contact) |
| `Label_6665597451751814886` | `Add label to message1/2/3` | AI draft created (existing contact) |

> ⚠️ Gmail label IDs are account-specific. Verify these match your Gmail account before deploying.

---

## Known Issues

> **🔴 Critical — Fix before production:**

- **Hardcoded HubSpot email in `Search contacts1`:** The filter contains a hardcoded test address (`coreyzuzic@hotmail.com`). Replace with:
  ```
  ={{ $('Get a message').item.json.from.value[0].address }}
  ```

> **🟡 Minor issues:**

- **`AI Agent2` uses default OpenRouter model** — no model is specified in `OpenRouter Chat Model2`. Confirm the default model is suitable for production.
- **`If3` has no false branch** — if all 3 agents return `No answer found`, the workflow ends silently with no draft and no label. Consider adding a fallback draft.
- **Date fields are Unix epoch (ms)** — the LLM is instructed to interpret them correctly, but validate this in testing.
- **4-message memory window** may be insufficient for long email threads.

---

## Setup & Deployment

1. **Import** the workflow JSON into your n8n instance.
2. **Configure credentials** for Gmail, HubSpot, Notion, and OpenRouter.
3. **Fix the hardcoded email** in `Search contacts1` (see Known Issues above).
4. **Verify Gmail label IDs** match your account — update if needed.
5. **Confirm Notion API access** to all three databases.
6. **Activate** the workflow in n8n.
7. **Monitor** the first 10–20 executions to validate routing, draft quality, and labelling.

---

## Tech Stack

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![GPT-5](https://img.shields.io/badge/OpenRouter-GPT--5-blue)
![Gmail](https://img.shields.io/badge/Gmail-API-red)
![HubSpot](https://img.shields.io/badge/HubSpot-CRM-orange)
![Notion](https://img.shields.io/badge/Notion-KB-black)

---

*TRT Australia — Internal Use Only*
