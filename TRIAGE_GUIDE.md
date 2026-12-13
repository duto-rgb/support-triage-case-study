# Triage guide

Response targets are example values for this demo.

| Priority | Meaning | First response |
|---|---|---|
| P1 | Safety or security risk | Immediately |
| P2 | Guest cannot use the room or a paid service, or a payment dispute | 15 minutes |
| P3 | Comfort problem with a workaround | 1 hour |
| P4 | General question or request | Same day |

```mermaid
flowchart TD
    A[Issue received] --> B{Safety or security risk?}
    B -- Yes --> P1[P1: alert duty manager and security]
    B -- No --> C{Stay blocked or money disputed?}
    C -- Yes --> P2[P2: act now, escalate if not fixable]
    C -- No --> D{Something broken or uncomfortable?}
    D -- Yes --> P3[P3: log and assign]
    D -- No --> P4[P4: answer or schedule]
    P1 --> F[Record, follow up, close]
    P2 --> F
    P3 --> F
    P4 --> F
```

## Rules
- Acknowledge first, then investigate.
- Never promise a refund or upgrade without authority.
- Unsure between two levels? Pick the higher one.
