# Support Triage AI Agent — n8n Workflow

An AI-powered support triage agent built in n8n. Accepts a customer message via webhook, classifies it using OpenAI, routes it by urgency, and returns a structured JSON confirmation.

---

## Workflow Canvas

![Workflow](./workflow-screenshot.png)

> Add your n8n canvas screenshot here as `workflow-screenshot.png`

---

## Architecture

```
Webhook (POST)
    ↓
Extract & Build Prompt  [Code node]
    ↓
OpenAI — Classify Message  [GPT-4o-mini]
    ↓
Parse AI Response  [Code node]
    ↓
Route by Urgency  [Switch node]
    ├── High   → Slack #support-urgent
    ├── Medium → Gmail confirmation
    └── Low    → Google Sheets log
         ↓
    Build Response  [Code node]
         ↓
    Respond to Webhook
```

---

## How to Import

1. Open n8n → **Workflows** → top-right `⋯` → **Import from file**
2. Select `workflow.json`
3. Add credentials for: OpenAI, Slack, Gmail, Google Sheets
4. Click **Test workflow** → send a POST request to the webhook URL

---

## Example Input

Send a `POST` request to your webhook URL with `Content-Type: application/json`:

```json
{
  "customer_id": "cust_001",
  "name": "Priya Sharma",
  "email": "priya@example.com",
  "message": "My payment failed twice and I still got charged. This is urgent.",
  "channel": "web"
}
```

---

## Example Output

The webhook returns:

```json
{
  "status": "received",
  "ticket_id": "TKT-1749955463821",
  "category": "billing",
  "urgency": "high",
  "summary": "Customer was double-charged after a payment failure and needs urgent resolution.",
  "message": "Your request has been routed to our team."
}
```

**Routing result for this input:** `urgency: high` → Slack message posted to `#support-urgent`

---

## Node Breakdown

| Node | Type | What it does |
|---|---|---|
| Webhook | Trigger | Receives POST request, passes `body` downstream |
| Extract & Build Prompt | Code | Validates fields, constructs AI prompt string |
| OpenAI — Classify Message | OpenAI | Sends prompt to GPT-4o-mini, gets JSON classification |
| Parse AI Response | Code | Parses AI output, merges with customer data, generates ticket ID |
| Route by Urgency | Switch | Branches on `urgency` field: high / medium / low |
| Slack — #support-urgent | Slack | Posts alert for high-urgency tickets |
| Gmail — Send Confirmation | Gmail | Sends acknowledgement email for medium-urgency |
| Google Sheets — Log Ticket | Sheets | Appends row for low-urgency tickets |
| Build Response | Code | Constructs clean JSON response object |
| Respond to Webhook | Response | Sends final JSON back to caller |

---

## Files

```
support-triage-agent/
├── workflow.json          # Import this into n8n
├── workflow-screenshot.png
└── README.md
```

---

## Tools Used

- [n8n](https://n8n.io) — Workflow automation
- [OpenAI GPT-4o-mini](https://platform.openai.com) — AI classification
- [Hoppscotch](https://hoppscotch.io) — Webhook testing
- Slack, Gmail, Google Sheets — Output destinations