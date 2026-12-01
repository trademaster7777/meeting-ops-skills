# Client Meeting Skills

Free Agent Skills for **Cursor** and **Claude Code**. They turn messy meeting notes into a timed agenda, decisions with named owners, and a chase list you can send after you review it.

There are three skills. Each one works alone. None of them send anything on their own.

## What's in this repo

| Skill | When to use it |
| --- | --- |
| [`meeting-agenda`](skills/meeting-agenda/SKILL.md) | Before a call: a goal plus leftover items → timed agenda, decisions to lock, questions to ask, and items not to reopen |
| [`meeting-to-decisions`](skills/meeting-to-decisions/SKILL.md) | After a call: messy notes or a transcript → locked decisions, owned actions, parked items, and open questions |
| [`action-chase`](skills/action-chase/SKILL.md) | Mid-week: a decision object or action list → chase list by owner (overdue vs. upcoming) plus short nudge drafts |

Each skill is a standard `SKILL.md` folder, so the same folders work in both Cursor and Claude Code. Each folder also includes a `BEFORE-AFTER.md` with labeled EXAMPLE DATA.

## Install

### Option A: skills CLI

```bash
npx skills add trademaster7777/meeting-ops-skills
```

The CLI picks up every `skills/*/SKILL.md`.

### Option B: Claude Code

For one project, run this from the folder where you run `claude`:

```bash
mkdir -p .claude/skills
cp -R /path/to/meeting-ops-skills/skills/* .claude/skills/
```

For every project on this machine, copy the same folders into `~/.claude/skills/` instead.

### Option C: Cursor

For one project, run this from the project folder:

```bash
mkdir -p .cursor/skills
cp -R /path/to/meeting-ops-skills/skills/* .cursor/skills/
```

For every project, use `~/.cursor/skills/`. Cursor also reads `.agents/skills/`.

### Using the skills

Open a new Agent chat, or restart the editor. Run `/meeting-agenda`, `/meeting-to-decisions`, or `/action-chase`. You can also paste your notes and ask the agent to use the matching skill.

**Separate voices per client:** duplicate a skill folder, rename both the folder and the `name:` frontmatter, then edit only the "Swap this" block in the copy.

## Before / after (example data)

The sample below is **EXAMPLE DATA**: made-up kickoff notes for an HVAC business. It is not a real client. Do not send it.

### Before (raw paste)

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

### After (`meeting-to-decisions`, shortened)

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

actions:
  - id: A1
    text: Drop 7-day voicemail zip in shared Drive
    owner: Marcus Bell
    due: 2026-09-10
    status: open

parked_not_decided:
  - Homepage rewrite — "later maybe," not locked

open_questions:
  - ServiceTitan role: view-only or propose-slot? Marcus will check with admin

human_pass_required: true
```

**What changed:**

- Scattered discussion becomes numbered decisions, each backed by a quote from the notes.
- Requests that were declined or deferred are parked. They are not added to scope.
- Missing facts stay as open questions. The skill does not fill them in.

The full sample, with every decision and the draft summary email, is in [`skills/meeting-to-decisions/BEFORE-AFTER.md`](skills/meeting-to-decisions/BEFORE-AFTER.md).

## How they fit together

1. **Before the meeting:** run `meeting-agenda`.
2. **After the meeting:** paste your notes into `meeting-to-decisions`.
3. **Mid-week:** paste the resulting decision object into `action-chase`.

Each skill also works by itself.

## Design rules

- Every output is a decision object with a confidence gate. If the notes are too thin, you get `needs_clarification` instead of a confident guess.
- `human_pass_required: true` is always set. Drafts stay drafts until you review them.
- The skills never invent owners, dates, prices, or scope.
- EXAMPLE DATA is fictional. It is not a case study or a testimonial.

## Want the full client-delivery pack?

These three skills cover meetings. The paid pack covers the rest of a client engagement: intake, a one-page working offer, kickoff, Friday status, change orders, access chase, escalation routing, testimonials, offboarding, and go-live QA.

**Cursor / Claude Code Client Skills**, $39: https://aimoneykits.gumroad.com/l/cursor-claude-client-skills

It uses the same `SKILL.md` format. You get digital files only, with no done-for-you calls.

## License

MIT. See [LICENSE](LICENSE).
