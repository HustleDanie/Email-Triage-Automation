# Billing reply template

Used when `category == "billing"` and `should_reply == true`.

Variables available:
- `{{ $json.firstName }}`
- `{{ $json.priority }}`

## Body

```
Hi {{ $json.firstName }},

Thanks for reaching out — your message has been forwarded to our finance team and they'll respond within 2 business days.

For faster resolution on these common requests, please include in your reply:
  • Your account email (if different from the sender address)
  • The invoice number or payment reference
  • What you'd like to happen (refund, change, cancel, clarify, etc.)

This is an automated acknowledgement.
```

## Notes

- Billing emails are forwarded to the finance alias (currently `finance@example.com` — update before activation) in addition to the auto-reply.
- No CRM / ticketing system is touched for billing — finance owns the follow-up via email.
