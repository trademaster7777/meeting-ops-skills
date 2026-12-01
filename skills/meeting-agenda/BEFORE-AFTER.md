# BEFORE / AFTER — Meeting Agenda (EXAMPLE DATA)

**Label:** EXAMPLE DATA. Fake HVAC AI-audit kickoff prep. Not a real client. Do not send.

---

## BEFORE (raw paste)

```
Kickoff call tomorrow 2026-09-08 at 10am CT. 45 minutes.
Priya (owner) + Marcus (office). Us: A. Ortega.

We already talked last week: $1200/mo, start around Sep 8, AI front-desk for voicemails.
Priya was unsure about live phone.
Marcus mentioned rewriting the website homepage and maybe ads.
Priya said she might want to post GBP replies herself.

Need to lock: what's in week 1, Friday status time, who approves sends,
emergency path (they have gas / CO / no-heat rules), ServiceTitan access,
and when we get a voicemail sample.

Do not promise "same-day guaranteed" — Priya already hates that phrase
from a prior marketing person.

I don't know if Marcus can stay the whole 45 minutes.
```

---

## AFTER (skill output)

```yaml
action: agenda_ready
confidence: 0.95
meeting:
  date: 2026-09-08
  time: 10am
  duration: 45 minutes
  timezone: CT
  attendees: [Priya (owner), Marcus (office), A. Ortega (operator)]
  goal: Lock week-1 scope, cadence, approver, emergency path, and sample access for the River North HVAC AI front-desk kickoff (EXAMPLE)

agenda:
  - id: I1
    timebox: 5 min
    title: Recap last week's working assumptions
    purpose: Confirm fee, start date, and voicemail-first shape without relitigating them
    desired_decision: none
  - id: I2
    timebox: 15 min
    title: Week-1 in-scope / out-of-scope
    purpose: Lock what ships this week vs what stays out
    desired_decision: Week-1 scope including live phone, homepage, and ads
  - id: I3
    timebox: 10 min
    title: Cadence, approver, emergency path
    purpose: Lock Friday status time, who approves sends, and the gas/CO/no-heat path
    desired_decision: Status cadence + approver + emergency contact order
  - id: I4
    timebox: 10 min
    title: Access and samples
    purpose: Lock ServiceTitan role and when a voicemail sample arrives
    desired_decision: Access path + sample due date
  - id: I5
    timebox: 5 min
    title: Recap and next actions
    purpose: Read back locked decisions and owners before hanging up
    desired_decision: none

decisions_to_lock:
  - Week-1 in-scope work (voicemail/front-desk vs live phone)
  - Homepage rewrite and ads — in, later, or out
  - Friday status day and time
  - Approver for anything sent under the client brand
  - Emergency path for gas / CO / no-heat
  - ServiceTitan access level
  - When a voicemail sample is delivered
  - Who drafts vs who posts GBP replies

questions_to_ask:
  - text: Is live phone in or out of week 1?
    ask_of: Priya
  - text: Homepage rewrite and ads — this month, later, or out?
    ask_of: Priya
  - text: What time should Friday status land, and in which timezone?
    ask_of: unknown
  - text: Who approves anything that goes out under the River North HVAC name?
    ask_of: Priya
  - text: For gas / CO / no-heat, who gets the call first, and may we promise an ETA?
    ask_of: unknown
  - text: ServiceTitan — view-only or propose-slot? Who confirms with the admin?
    ask_of: Marcus
  - text: When can a voicemail sample land in shared Drive, and who drops it?
    ask_of: Marcus
  - text: GBP replies — operator drafts, Priya posts, or something else?
    ask_of: Priya
  - text: Can Marcus stay for the full 45 minutes?
    ask_of: Marcus

do_not_reopen:
  - Banned claim — never write "same-day guaranteed" (Priya already prohibited this)

parked_for_later: []

open_unknowns:
  - Whether Marcus can stay the full 45 minutes
  - Friday status time (not set yet)
  - Emergency contact order (rules exist; order not stated)
  - ServiceTitan role (not confirmed)

red_flags:
  - Homepage and ads were raised by Marcus; do not treat them as in-scope until Priya locks them

do_not_invent:
  - Last names (the notes only have Priya, Marcus, A. Ortega)
  - Exact emergency call order
  - Friday status time
  - ServiceTitan role

human_pass_required: true
agenda_for_invite: |
  River North HVAC kickoff — Tue 2026-09-08, 10am CT, 45 min (EXAMPLE, draft only)
  Goal: lock week-1 scope, cadence, approver, emergency path, and samples.
  5 min  Recap last week's assumptions ($1,200/mo, start ~Sep 8, voicemail-first)
  15 min Week-1 in/out (live phone, homepage, ads)
  10 min Friday status time, send approver, gas/CO/no-heat path
  10 min ServiceTitan access + voicemail sample due date
  5 min  Read-back and owners
  Do not reopen: never use "same-day guaranteed."
```

### What changed

- A loose prep dump became a 45-minute agenda whose timeboxes fit the invite
- Homepage/ads stayed as questions to lock, not assumed in-scope
- "Same-day guaranteed" was parked as do-not-reopen, not put back on the table
- Unknowns (Marcus's full-slot availability, Friday time, emergency order, ServiceTitan role) stayed listed — not filled in
- Confidence 0.95 because goal, attendees, date, time, and duration were all explicit
