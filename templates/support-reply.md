# Support reply template

Used when `category == "support"` and `should_reply == true`.

Variables available from the Normalize & Decide node:
- `{{ $json.firstName }}` — first token of the sender's display name, falls back to `"there"`
- `{{ $json.priority }}` — `low | normal | high | urgent`

## Body

```
Hi {{ $json.firstName }},

Thanks for reaching out — we received your message and our support team has it in their queue.

Expected response time:
  • Priority normal / low — within 1 business day
  • Priority high / urgent — within 4 business hours

If this is a production outage, reply with URGENT in the subject line and we will escalate immediately.

This is an automated acknowledgement — a human will follow up on the thread shortly.
```

## Notes

- Sent via Gmail **Reply** (not Send) so the customer sees one thread.
- The currently-deployed body is inlined in the `Gmail Reply In-Thread` node. This file exists so non-technical teammates can propose copy changes without opening n8n.
