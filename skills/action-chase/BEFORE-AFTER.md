# BEFORE / AFTER — Action Chase (EXAMPLE DATA)

**Label:** EXAMPLE DATA. Fake HVAC AI-audit mid-week chase. Not a real client. Do not send.

This follows the sample decision object in `skills/meeting-to-decisions/BEFORE-AFTER.md`. Today in the example is Wednesday, 2026-09-10.

---

## BEFORE (raw paste)

```
as_of: 2026-09-10

From the 2026-09-08 kickoff (River North HVAC, EXAMPLE):

actions:
  - id: A1
    text: Drop 7-day voicemail zip in shared Drive
    owner: Marcus Bell
    due: 2026-09-10
    status: open
  - id: A2
    text: Confirm ServiceTitan role (view-only vs propose-slot) with admin
    owner: Marcus Bell
    due: unknown
    status: open

Locked, not chased as new work:
  Friday status cadence = 3pm CT (owner: A. Ortega)
  Approver for sends = Priya Shah
  Emergency path = call Marcus first, then Priya; never promise ETA
  Operator drafts GBP replies; Priya posts (for now)

Already done: nothing from Marcus yet. Zip is not in Drive. ServiceTitan
role still unconfirmed. Friday status is not due until Friday.
```

---

## AFTER (skill output)

```yaml
action: chase_ready
confidence: 0.95
as_of: 2026-09-10
by_owner:
  - owner: Marcus Bell
    items:
      - id: A1
        text: Drop 7-day voicemail zip in shared Drive
        due: 2026-09-10
        status: due_today
        evidence: "due: 2026-09-10; notes say zip is not in Drive"
      - id: A2
        text: Confirm ServiceTitan role (view-only vs propose-slot) with admin
        due: unknown
        status: undated
        evidence: "due: unknown; notes say role still unconfirmed"

nudge_drafts:
  - owner: Marcus Bell
    channel: email
    body: |
      Hi Marcus — checking on two items from Tuesday's kickoff (draft only, EXAMPLE):
      1) The 7-day voicemail zip for shared Drive, due today (Wed 9/10).
      2) ServiceTitan role (view-only vs propose-slot) — still need the admin confirmation; no due date was set.
      If the zip is already in Drive, a link is enough. Thanks.
      — A. Ortega

skipped_undated_not_overdue:
  - A2 Confirm ServiceTitan role (view-only vs propose-slot) with admin — no due date, so not marked overdue

open_questions: []

red_flags: []

do_not_invent:
  - A due date for ServiceTitan confirmation
  - A dated chase item for Friday status (cadence is locked; it is not due until Friday, and it was not in the action list)
  - Any work for Priya to chase this week (her locked items are approvals / posting, not dated actions)

human_pass_required: true
```

### What changed

- Marcus's zip, due today and still missing, is `due_today` — not quietly ignored
- ServiceTitan confirmation stays `undated` and is listed under `skipped_undated_not_overdue` instead of being marked late
- Friday status is not turned into a new action or marked overdue on Wednesday
- The nudge draft names only the two Marcus items the notes support, and does not invent a ServiceTitan deadline
- Confidence 0.95 because `as_of`, owners, and a structured action list were all explicit
