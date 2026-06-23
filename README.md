# n8n Text Classification API — Demo

A lightweight n8n workflow that receives text via webhook, sends it to OpenAI GPT-4o-mini for classification, and returns a structured JSON response. Built as a proof-of-concept for automating manual text triage in business workflows.

## What it does

Incoming text → GPT-4o-mini → structured JSON output

```json
{
  "category": "request",
  "priority": "high",
  "action_required": true,
  "summary": "Need to schedule a meeting to discuss contract renewal before Friday.",
  "deadline_mentioned": true
}
```

## Workflow structure

| Node | Type | Role |
|------|------|------|
| Webhook | Trigger | Receives POST requests at `/classify` |
| Message a model | OpenAI | Classifies text using GPT-4o-mini |
| Code in Python | Transform | Extracts clean text from OpenAI response |
| Respond to Webhook | Output | Returns structured JSON to the caller |

## Input format

```json
{
  "text": "Your text here"
}
```

## Setup

1. Import `workflow.json` into your n8n instance
2. Add your OpenAI API key
3. Activate the workflow
4. Send POST requests to the production webhook URL

## Test it

```python
import requests

response = requests.post(
    "https://your-instance.app.n8n.cloud/webhook/classify",
    json={"text": "I need to schedule a meeting before Friday to discuss the contract renewal."}
)

print(response.json())
```

## Output fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | string | `inquiry`, `complaint`, `request`, or `other` |
| `priority` | string | `high`, `medium`, or `low` |
| `action_required` | boolean | Whether immediate action is needed |
| `summary` | string | One-sentence summary of the input |
| `deadline_mentioned` | boolean | Whether a deadline or date was mentioned |

## Stack

- [n8n](https://n8n.io) — workflow automation
- OpenAI GPT-4o-mini — text classification
- Python (n8n Code node) — response parsing
