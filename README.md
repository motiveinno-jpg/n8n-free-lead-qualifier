# Inbound Lead Qualifier (Free) — n8n + Claude

A small, self-contained n8n workflow that scores inbound leads with Claude and returns a **draft** reply for a human to review.

A website form POSTs a lead to an n8n webhook. The workflow validates the payload, sends it to Anthropic's Messages API, and returns:

- a 0–100 score and a temperature (`Hot` / `Warm` / `Cold`)
- a short summary, signals, and missing information
- a recommended next step
- a draft reply (subject + body), flagged `review_required: true`

**It never sends email.** The draft comes back to the caller and stops there.

Built-in n8n nodes only — no community nodes, no extra npm packages, no hardcoded API keys.

**Workflow file:** [`01-inbound-lead-qualifier-free.json`](./01-inbound-lead-qualifier-free.json) — import it straight into n8n.

---

## Flow

`Webhook — New Lead` (POST) → `Validate & Build Prompt` (Code) → `Valid lead?` (IF) → `Claude API — Qualify Lead` (HTTP Request) → `Parse Qualification & Draft` (Code) → `Hot lead?` (IF) → `Hot — notify sales (optional)` / `Warm / Cold — review queue (optional)` (No-Op) → `Respond — Lead JSON` (Respond to Webhook).

Invalid payloads branch to `Respond — 400 Bad Request`.

| Node | Type | Version |
|---|---|---|
| Webhook — New Lead | `webhook` | 2 |
| Validate & Build Prompt | `code` | 2 |
| Valid lead? | `if` | 2.2 |
| Claude API — Qualify Lead | `httpRequest` | 4.2 |
| Parse Qualification & Draft | `code` | 2 |
| Hot lead? | `if` | 2.2 |
| Hot — notify sales (optional) | `noOp` | 1 |
| Warm / Cold — review queue (optional) | `noOp` | 1 |
| Respond — Lead JSON | `respondToWebhook` | 1.1 |
| Respond — 400 Bad Request | `respondToWebhook` | 1.1 |

Built for n8n v1.x (Cloud or self-hosted Community Edition). The canvas includes three sticky notes: overview, setup, and optional next steps after the draft.

## Model and provider

- **Provider:** Anthropic — Messages API, `POST https://api.anthropic.com/v1/messages` (header `anthropic-version: 2023-06-01`)
- **Model:** `claude-sonnet-5-6`, `max_tokens: 1500`, HTTP timeout 120 s
- No streaming, no tool use, no temperature override
- Usage is billed by Anthropic to the owner of the API key

To use another model, change `body.model` in the `Validate & Build Prompt` Code node.

## Required environment variable

One credential: an Anthropic API key, read as `ANTHROPIC_API_KEY`.

The HTTP Request node sends it as the header `x-api-key: ={{ $env.ANTHROPIC_API_KEY }}`. The key is never written into the workflow JSON.

- **Self-hosted:** add `ANTHROPIC_API_KEY=...` to the environment n8n runs in, then restart n8n.
- **n8n Cloud:** `$env` is not available there. Create an n8n **Variable** named `ANTHROPIC_API_KEY` and change the header value to `={{ $vars.ANTHROPIC_API_KEY }}`, or use a Header Auth credential instead.

## Import in 3 steps

1. **Import** — in n8n: Workflows → **Import from File** (or paste the JSON from `01-inbound-lead-qualifier-free.json` onto the canvas). Save.
2. **Add the key** — make `ANTHROPIC_API_KEY` available as described above.
3. **Test, then activate** — click **Execute workflow** (it listens on the TEST url), POST a lead with curl (below). When you get HTTP 200, Save and toggle **Active**. Production URL: `POST https://<your-n8n-host>/webhook/inbound-lead-qualifier-free`.

```bash
curl -X POST "<TEST_URL>" -H "Content-Type: application/json" \
  -d '{"name":"Dana Whitfield","email":"dana@example.com","company":"Brightline Marketing","message":"We need help automating our client intake. Budget around $5k and we want to start next month. Can you help?","source":"website-contact-form"}'
```

## Input

POST JSON:

| Field | Required | Rule |
|---|---|---|
| `name` | yes | non-empty after trim |
| `email` | yes | must match `^[^\s@]+@[^\s@]+\.[^\s@]+$` |
| `message` | yes | 10–8,000 characters (after trim) |
| `company` | no | sent as `(not provided)` when empty |
| `source` | no | defaults to `website` |

A payload that breaks a rule returns HTTP 400 with `{ "ok": false, "error": "…" }` and **no Anthropic call is made** — for example `{ "ok": false, "error": "\"email\" must be a valid email address" }`.

Sample input:

```json
{
  "name": "Dana Whitfield",
  "email": "dana@example.com",
  "company": "Brightline Marketing",
  "message": "We need help automating our client intake. Budget around $5k and we want to start next month. Can you help?",
  "source": "website-contact-form"
}
```

## Output

HTTP 200 returns one JSON object. Sample output (illustrative — the model's wording will differ):

```json
{
  "ok": true,
  "lead": {
    "name": "Dana Whitfield",
    "email": "dana@example.com",
    "company": "Brightline Marketing",
    "source": "website-contact-form",
    "message": "We need help automating our client intake. Budget around $5k and we want to start next month. Can you help?"
  },
  "qualification": {
    "score": 82,
    "temperature": "Hot",
    "priority_queue": true,
    "summary": "Clear need for client-intake automation, a stated budget around $5k, and a start date next month.",
    "signals": [
      "Budget around $5k stated",
      "Wants to start next month",
      "Specific problem: client intake"
    ],
    "missing_info": [
      "Monthly lead volume",
      "Current tools or CRM",
      "Who signs off on the budget"
    ]
  },
  "recommended_next_step": "Offer a 20-minute discovery call this week to scope the intake flow.",
  "draft_reply": {
    "subject": "Re: automating your client intake",
    "body": "Hi Dana, ... (90–150 words, written in the lead's language)"
  },
  "review_required": true,
  "draft_status": "DRAFT ONLY - a human must review and send. This workflow never sends email.",
  "parse_fallback": false,
  "generated_at": "2026-12-29T13:10:00.000Z",
  "model": "claude-sonnet-5-6"
}
```

| Field | Meaning |
|---|---|
| `qualification.score` | 0–100, scored against the rubric in the system prompt (budget signal 25, urgency 20, fit 25, authority 15, clarity 15) |
| `qualification.temperature` | `Hot` 70–100, `Warm` 40–69, `Cold` 0–39 |
| `qualification.priority_queue` | `true` when `temperature` is `Hot` |
| `qualification.signals` / `missing_info` | What the model found in the lead, and what a salesperson should still ask or verify |
| `recommended_next_step` | One concrete action for the sales owner |
| `draft_reply.subject` / `.body` | A suggested first reply, 90–150 words, at most two clarifying questions — for a human to review and send |
| `review_required` | Always `true` |
| `parse_fallback` | `true` if the model's reply could not be parsed as JSON; the raw text is then in `draft_reply.body` |

## Human approval

The workflow is draft-only by design. It has no email, Slack-sending, or CRM-write node: the draft reply is returned to the caller with `review_required: true` and `draft_status` set to `"DRAFT ONLY - a human must review and send. This workflow never sends email."` The two optional No-Op branches (`Hot — notify sales`, `Warm / Cold — review queue`) are empty placeholders where you can wire your own alert or draft-saving step — still a human decision. Never auto-send the generated draft.

## Privacy — what leaves your n8n instance

The lead's `name`, `email`, `company`, `source`, `message`, and the request timestamp are sent over HTTPS to Anthropic's Messages API (`https://api.anthropic.com/v1/messages`) to generate the score and draft. That is the only external call in the workflow, and the workflow stores nothing. How Anthropic handles API data is governed by your own agreement with Anthropic — make sure sending these lead fields to that API fits your leads' consent and your company policy before pointing it at real leads, and use obviously fake data when you test.

## Known limitations

- The score is a model judgment against a prompt rubric, not a calibrated model — treat it as a triage hint, not ground truth. The rubric weights are plain text in the system prompt and easy to change.
- No persistence: the result is returned to the caller but not stored. Add a CRM, Sheets, Notion, or Gmail **draft** node (or capture the webhook response on your form side) if you want a record.
- No retry or backoff: an Anthropic outage or rate limit fails that request.
- Once active, the webhook path is public: the workflow has no auth, rate limiting, captcha, or duplicate-submission check. Put a proxy or rate limit in front of it if you expose it to the internet.
- One lead per call, `message` capped at 8,000 characters, no attachments, no streaming, no tool use.
- The model string is a snapshot (`claude-sonnet-5-6`) — update it when Anthropic changes model names.
- Built for n8n v1.x; older versions are untested.
- The draft reply follows the language of the lead's message (the prompt asks for that), while the JSON keys stay in English.
- Not a spam filter: a junk message still gets scored (probably Cold) and still costs one API call.

## If you want the rest of the set

This workflow is free and complete on its own (MIT). I also packaged four more Claude + n8n workflows for small-business admin — daily morning briefing, proposal draft generator, competitor news digest, support reply assistant — as the **Small Business AI Ops Pack** ($39 one-time, 14-day refund): https://ai-ops-pack.pages.dev

## License

MIT — use it, modify it, and share it, including commercially. Provided as-is, without warranty of any kind.
