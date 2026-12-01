# BEFORE / AFTER — Meeting → Decisions (EXAMPLE DATA)

**Label:** EXAMPLE DATA. Fake HVAC AI-audit kickoff. Not a real client. Do not send.

---

## BEFORE (raw paste)

```
Call 2026-09-08 with Priya (owner) + Marcus (office). Us: A. Ortega.

Priya: We want the AI front-desk thing for voicemails but not the live phone.
Marcus: Can you also rewrite the website homepage? And maybe ads?
Priya: No ads this month. Homepage later maybe.
We agreed Friday status at 3pm CT.
Priya approves anything that goes out under River North HVAC.
Gas smell / CO / no-heat below 20F = call Marcus first, then Priya. Do not promise ETA.
Start Sep 8. Price still $1200/mo as discussed last week.
Marcus will drop a 7-day voicemail zip in Drive by Wednesday.
Priya still thinking about GBP replies — she wants to post herself for now.
Someone said "same-day guaranteed" on the marketing call last month — Priya said never write that.
Open: do we get ServiceTitan view-only or propose-slot? Marcus will check with their admin.
```

---

## AFTER (skill output)

```yaml
action: decisions_locked
confidence: 0.91
meeting:
  date: 2026-09-08
  attendees: [Priya Shah (owner), Marcus Bell (office), A. Ortega (operator)]
  topic: AI front-desk kickoff — River North HVAC (EXAMPLE)

decisions:
  - id: D1
    text: In-scope week 1 = voicemail/form slot proposals + Friday status; live phone out of scope
    owner: both
    evidence: "Priya: AI front-desk for voicemails but not the live phone"
  - id: D2
    text: Ads out of scope this month
    owner: Priya
    evidence: "Priya: No ads this month"
  - id: D3
    text: Friday status cadence = 3pm CT
    owner: A. Ortega
    evidence: "We agreed Friday status at 3pm CT"
  - id: D4
    text: Approver for sends = Priya Shah
    owner: Priya
    evidence: "Priya approves anything that goes out under River North HVAC"
  - id: D5
    text: Emergency path = call Marcus first, then Priya; never promise ETA
    owner: A. Ortega
    evidence: gas/CO/no-heat rule stated on call
  - id: D6
    text: Start 2026-09-08; fee $1,200/mo as previously discussed
    owner: both
    evidence: "Start Sep 8. Price still $1200/mo"
  - id: D7
    text: Operator drafts GBP replies; Priya posts (for now)
    owner: Priya
    evidence: "she wants to post herself for now"
  - id: D8
    text: Banned claim — never write "same-day guaranteed"
    owner: A. Ortega
    evidence: Priya prohibition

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
  - id: A3
    text: Send scope one-pager + escalation policy for Priya yes
    owner: A. Ortega
    due: 2026-09-09
    status: open

parked_not_decided:
  - Homepage rewrite — Priya said "later maybe"; not in week-1 scope
  - Ads — declined this month

open_questions:
  - ServiceTitan permission level still unknown (blocks access checklist)

red_flags: []
do_not_invent:
  - No price changes beyond the $1,200/mo already stated
  - No "homepage in scope" — it was parked
  - No ETA promises on emergencies

human_pass_required: true
summary_for_email: |
  Locked: voicemail/form proposals + Friday 3pm CT status @ $1,200/mo.
  Out: live phone, ads this month. GBP drafts only (Priya posts).
  Marcus: voicemail zip by Wed + ServiceTitan role confirm.
  Emergency: call Marcus → Priya; no ETAs. Banned: "same-day guaranteed."
```

### What changed
- Scattered talk → numbered decisions with evidence quotes
- Marcus’s homepage/ads asks → parked or declined, not silently scoped in
- Confidence 0.91 because attendees, fee, cadence, and approver were explicit; ServiceTitan left as open question (not invented)
