# [Feature Area Name]

## What This Is
2–3 sentences. What this module owns, what problems it solves, what systems it touches.

## Module Rules
STOP. Read before writing any code.

| # | Rule | Violation Consequence |
|---|------|-----------------------|
| 1 | [Imperative rule — what you MUST do or NEVER do] | [What breaks if you don't — ideally with a ticket reference] |

## Dependencies
Cross-feature infrastructure this module touches.
- Example: Payment webhook → triggers invoice update → triggers notification
- Example: Changes to this module require cache invalidation on deploy

## Tickets
| Ticket | Date | Status | Summary |
|--------|------|--------|---------|
| TICKET-001 | YYYY-MM-DD | Done | One-liner of what was done |

## Gotchas
Things that surprised us. Not rules — just hard-won non-obvious knowledge.
- Example: Soft-deleted records are still returned by the default scope here
