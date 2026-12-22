# Ticket convention

Tickets are markdown files in `tickets/`, one per ticket. No ticket tool is used;
files are created and edited by hand (or by the workflow commands).

## File name and ID

`tickets/RSM-<n>-<kebab-slug>.md`. IDs are `RSM-1`, `RSM-2`, … Take the next free number
(highest existing `RSM-<n>` plus one). IDs are never reused.

## Format

```markdown
---
id: RSM-12
title: Short imperative title
status: todo        # todo | in-progress | done
created: 2026-12-23
---

What to build, in plain terms.

**Acceptance criteria:**
- [ ] Observable result

Discovery: <topic>
Spec: <spec-name>
```

## Rules

- **Statuses:** `todo` → `in-progress` → `done`. Reopen sets the status back to what it was before close.
- **Group:** a ticket belongs to a spec through its last `Spec: <spec-name>` line. A ticket with no
  `Spec:` line, or with a `Released from spec: <spec-name>` line after its last `Spec:` line, is ungrouped.
- **Update:** append to the end of the body, above the trailing `Discovery:` / `Spec:` lines. Never rewrite existing text.
- **Comment:** append a paragraph starting `Comment (YYYY-MM-DD):`.
- **Build order:** `After: <spec-name>` lives in the spec's `overview.md` header, not in tickets.
- Links use names, never paths.
