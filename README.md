# Email Triage Automation Pipeline

A production-grade n8n workflow that turns a noisy shared inbox into a clean, classified, routed, auto-acknowledged ticket pipeline — without ever sending a reply to a bounce or looping into another bot.

**19 nodes. 4-stage pipeline. 5 production guards. 0 validation errors.**

## Workflow

![n8n Workflow](evidence/EmailParsing.png)

## Architecture

```
Gmail Trigger
  -> Extract & Loop Guard (Code: parse headers, run 5 RFC-3834 / daemon checks)
    -> Dedup via n8n Data Table (skip if messageId already seen)
      -> AI Email Classifier (LangChain Agent + GPT-4o-mini + Structured Output Parser)
        -> Normalize & Decide (Code: parse output, compute route_index + should_reply)
          -> Route by Category (Switch — 4 branches)
              ├ case 0 (support)  -> Zendesk Create Ticket   -> Slack #support
              ├ case 1 (sales)    -> HubSpot Upsert Contact  -> Slack #sales
              ├ case 2 (billing)  -> Forward to Finance      -> Slack #billing
              └ case 3 (low-conf) -> Apply Quarantine Label  -> Slack #email-review
                  [all four converge]
                       -> Log to email_log (n8n Data Table — full audit row)
                         -> Should Auto-Reply? (IF: confidence >= 0.7 AND no loop signals)
                            TRUE  -> Gmail Reply In-Thread (preserves threadId, In-Reply-To, References)
                            FALSE -> terminate (already logged + routed)
```

## Production Guards (the part that took the most thought)

- **RFC-3834 + daemon-regex auto-reply loop guard** — 5 sequential checks (`Auto-Submitted`, `Precedence: bulk|auto_reply|list`, daemon-address regex, self-loop, `List-Unsubscribe`). Without this, your auto-responder eventually replies to its own reply and your domain ends up on a deny-list.
- **Atomic `messageId` deduplication** — n8n Data Table `rowNotExists` check on `messageId` runs *before* any side-effecting node. Gmail trigger re-fires (which happen on reconnects) cannot double-ticket, double-notify, or double-reply.
- **LLM classifier with confidence threshold + human-review fallback** — when `confidence < 0.7`, the email is labeled and dropped into a `#email-review` Slack channel. It is **not** silently routed to a default bucket. Misrouting a sales lead into the support backlog is worse than asking a human for 30 seconds.
- **Gmail Reply, not Send** — preserves `threadId`, `In-Reply-To`, and `References` so the customer sees one conversation, not two parallel threads.
- **Per-branch error continuation** — every external API call (Zendesk, HubSpot, Slack, Gmail, data-table writes) has `onError: continueRegularOutput`. A Slack outage doesn't drop a Zendesk ticket. A HubSpot 429 doesn't kill the auto-reply.

## Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n Cloud |
| Classifier model | OpenAI GPT-4o-mini (temperature 0) |
| Agent framework | LangChain Agent (`@n8n/n8n-nodes-langchain.agent`) |
| Output schema | Structured Output Parser (manual JSON schema) |
| Email I/O | Gmail API (OAuth2) |
| CRM | HubSpot |
| Ticketing | Zendesk |
| Notifications | Slack |
| Audit + dedup store | n8n Data Tables |

## Workflow Nodes (19 total)

| # | Node | Type |
|---|---|---|
| 1 | Gmail Trigger | Trigger |
| 2 | Extract & Loop Guard | Code (JS) |
| 3 | Dedup (skip if seen) | Data Table |
| 4 | OpenAI Chat Model | LM Chat OpenAI |
| 5 | Classification Schema | Structured Output Parser |
| 6 | AI Email Classifier | LangChain Agent |
| 7 | Normalize & Decide | Code (JS) |
| 8 | Route by Category | Switch (4 cases) |
| 9 | Zendesk Create Ticket | Zendesk |
| 10 | Slack #support | Slack |
| 11 | HubSpot Upsert Contact | HubSpot |
| 12 | Slack #sales | Slack |
| 13 | Forward to Finance | Gmail |
| 14 | Slack #billing | Slack |
| 15 | Apply Quarantine Label | Gmail |
| 16 | Slack #email-review | Slack |
| 17 | Log to email_log | Data Table |
| 18 | Should Auto-Reply? | IF |
| 19 | Gmail Reply In-Thread | Gmail |

## Setup

### 1. Import the workflow

Import `workflows/email-triage.json` into your n8n instance (Workflows → Import from File).

### 2. Create the dedup data table

Create an n8n Data Table named `email_log` with these columns:

| Column | Type |
|---|---|
| `messageId` | string |
| `threadId` | string |
| `fromAddress` | string |
| `subject` | string |
| `category` | string |
| `confidence` | number |
| `routed_to` | string |
| `replied` | boolean |
| `timestamp` | date |

Copy the generated `dataTableId` and paste it into both the **Dedup (skip if seen)** and **Log to email_log** nodes (the JSON has `<YOUR-EMAIL-LOG-DATATABLE-ID>` placeholders).

### 3. Wire credentials

| Credential | Attach to |
|---|---|
| Gmail OAuth2 | Gmail Trigger, Forward to Finance, Apply Quarantine Label, Gmail Reply In-Thread |
| OpenAI API key | OpenAI Chat Model |
| HubSpot OAuth2 | HubSpot Upsert Contact |
| Zendesk API | Zendesk Create Ticket |
| Slack OAuth2 (or bot token) | all 4 Slack nodes |

Invite your Slack bot to `#support`, `#sales`, `#billing`, and `#email-review`.

### 4. Update placeholders

- **`Extract & Loop Guard`** → replace `<YOUR-BOT-ADDRESS>` with the mailbox Gmail Trigger watches. The loop guard uses this to detect self-loops.
- **`Forward to Finance`** → replace `finance@example.com` with your real finance alias.
- **Slack channel names** — change if you don't use the defaults above.

### 5. (Optional) Tune the confidence threshold

In `Normalize & Decide`, the default is `CONFIDENCE_THRESHOLD = 0.7`.
Lower → more auto-replies (more risk of miscategorization).
Higher → more human review (more safety).

## Loop-prevention test (mandatory before production)

Skip this and you will eventually email-bomb a customer.

- [ ] Activate the workflow.
- [ ] Send a test email matching a routable category from a separate inbox. Confirm exactly **one** in-thread reply lands.
- [ ] From that same separate inbox, enable a vacation responder and reply to the bot's auto-reply.
- [ ] Confirm the bot does **not** respond a second time. (If it does, the loop guard regressed — check `Auto-Submitted` / `Precedence` header parsing in `Extract & Loop Guard`.)
- [ ] Re-trigger the same `messageId` from n8n's Executions tab. Confirm the dedup branch fires and no new ticket is created.

## Repo layout

```
workflows/   exported workflow JSON
docs/        portfolio + GitHub + LinkedIn writeup kits
evidence/    canvas screenshot, execution log exports (post-activation)
templates/   per-category auto-reply message bodies
CLAUDE.md    operating manual for AI agents extending this workflow
```

## License

MIT
