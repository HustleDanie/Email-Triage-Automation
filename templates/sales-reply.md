# Sales reply template

Used when `category == "sales"` and `should_reply == true`.

Variables available:
- `{{ $json.firstName }}`
- `{{ $json.priority }}`

## Body

```
Hi {{ $json.firstName }},

Thanks for your interest — your message is in front of our sales team and we'll respond within 4 business hours on weekdays.

A few things that will help us prepare a useful first reply:
  • Team size and current tooling
  • The problem you're trying to solve (not the feature you think you want)
  • Your target timeline

Feel free to reply here with any of that — or we'll ask on the follow-up.

This is an automated acknowledgement.
```

## Notes

- Contact is upserted in HubSpot before the reply fires (status: `NEW`).
- If `confidence < 0.7` the lead is flagged to `#email-review` instead and this reply is *not* sent — better to have a human triage an ambiguous lead than to auto-respond to a cold outreach.
