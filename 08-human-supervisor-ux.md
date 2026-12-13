# 08 — The Human Supervisor Experience & Comfort

> **Status:** Superseded in part — the supervisor loop survives as the oversight workspace inside doc 16; the desktop itself is doc 16.

The supervisor interface is not a desktop, terminal, or chat window: it is a phone-first control surface over a branching, agent-run system, built around one loop — the human states intent, watches agent forks compete, reads a plain-language verdict from an independent judge, and approves, rejects, or undoes with one thumb movement. Comfort is measurable on both sides of the glass: for the human, never being spammed, never being fooled, never needing two hands or a laptop, and knowing system health at a glance; for the agents, predictable APIs, stable semantics, and errors that explain themselves. One rule governs everything: the human supervises *decisions*, not *operations* — the moment the interface asks the human to perform an operation, the design has failed.

## Proposal

### The core loop: ask → watch → judge → decide → (undo)

1. **Ask.** The human states intent in plain language, by voice or text: "Make the nightly backup faster, it took 40 minutes yesterday." The system restates it as a short structured goal — what will change, what must not change, what "done" is measured by — and the human confirms it with one tap. Nothing runs against an unconfirmed restatement; most approval disasters are intent misunderstandings discovered too late.
2. **Watch.** The task fans out into forks. The human does not watch logs; they see one progress card per task: forks alive, which is leading, elapsed time, cost so far. Detail is one tap deeper, never the default.
3. **Judge.** An independent judge (outside the agents' reach) scores each fork against the goal's tests and the scoreboard. The human sees the verdict in plain language first — "Fork B finished in 11 minutes and passed all 14 checks. Fork A was faster (9 minutes) but skipped the integrity check, so it was disqualified." Numbers and a one-line diff per fork sit underneath.
4. **Decide.** Approve the winner, reject all, or send it back with a note. Approval merges exactly one fork (winner-takes-all; losers stay archived). Rejection is as cheap to reach as approval — never make "no" harder than "yes."
5. **Undo.** Every merge is a point on the timeline. Undo is not a restore procedure; it is moving the "now" marker back, with the system stating in advance what that parks: "2 merges happened after this point; they will be parked, not deleted, and can be re-applied."

### The timeline UI

The timeline is the home screen: a vertical river of system states, newest at top, readable in two seconds. Each state is a card — plain-language title ("Backup speedup merged"), timestamp, health dot, cost/time chips. Winners form the main current; forks are short side-branches that rejoin (merged) or end in a grey cap (archived loser). Forks are colour-coded by *outcome*, not agent: green passed, amber warnings, red disqualified, grey abandoned. Three signals sit permanently on top: health dot, "scoreboard vs. yesterday" sparkline, open-decision count. If all three are calm, the human learns to trust a two-second glance. Long-press zooms from a month down to an hour.

### Notifications discipline

Pushes are rationed by rule, not by a settings menu — allowed for exactly three classes: **(1) a decision is waiting**, only above a significance threshold the human set (routine pre-approved changes merge silently and surface in the briefing); **(2) money** — cap approached or crossed, a cost spike; **(3) breakage** — judge failure on a critical path, health turning red, a fork loop burning budget. Everything else is pull-only. Pushes batch: three decisions in an hour produce one notification, not three buzzes. Quiet hours are default-on. Target: **≤3 pushes/day** — and the system reports its own push count weekly.

### Approval UX that can't be fooled

Approval is the security boundary of the whole OS, designed against deception — including by a confused or compromised agent:

- **Fixed layout, no agent free-text in the decision zone.** Goal (the confirmed restatement) → What actually changed (system-generated object diff, not agent prose) → Judge results (failures named) → Cost → Reversibility ("undo returns to state #412"). Agent explanation lives *below*, fenced as commentary.
- **Permission changes are the loudest element.** Any new capability (network, object scope, resource usage) gets a separate red-bordered block with its own toggle — it cannot ride along inside a routine approval.
- **No urgency theatre.** Never "expires in 10 minutes." Manufactured urgency is how rubber-stamping happens.
- **Friction scales with blast radius.** Small, reversible, no permissions: one tap. System-wide or permission-granting: hold-to-confirm, full diff rendered.
- **Blind spots are shown.** "Not verified: behaviour under low disk." Hiding what the judge didn't check is a lie by omission.

### Accessibility and one-handed phone use

The supervisor's real posture is one hand, outdoors, distracted. All primary actions (approve, reject, undo, briefing) live in the bottom thumb arc with large targets; nothing important needs pinch, hover, or a second hand. Voice is first-class input for asking and for rejection notes. Every colour signal is paired with a shape or word (health is dot + label; outcomes are colour + icon), surviving colour-blindness and bright sunlight. Verdicts are written at reading age ~12 — plain language is an accessibility feature for everyone. The decide-flow works on a slow connection: the sheet is a few KB, decisions queue offline and sync later; the fork waits, safely unmerged.

### Comfort for agents

Agent comfort is throughput, not sentimentality: **typed, versioned APIs** returning structured results — never screen-scraped text — with old versions honoured; **stable semantics**, so a running fork finishes under the rules it started with; **errors that teach** — what failed, where, what was expected, what to try instead, machine-readable (self-correcting in one retry instead of five is 5x cheaper on that path); **published judge criteria**, so agents optimise toward the stated goal, not an opaque grader; and **cheap exploration** — nearly-free forks let the platform say "try it on a branch" instead of "be careful."

### Dropping into the Linux guest — and returning

Human apps (browser, office, media) live in the Linux guest, reached with one action ("Open desktop"). It opens full-screen but visibly framed — a persistent coloured border and a floating "Back to supervisor" button — so it's obvious you're inside the guest box. Guest state is snapshotted like everything else, so a bad day there is undoable from the timeline too. Returning is one tap or an edge swipe; the supervisor session is exactly where you left it, because it never closed — the guest is a room you visit, not a mode the machine switches into. If the guest hangs, the supervisor kills and restarts it from outside.

## Scenario walkthroughs

### 1. The morning briefing

07:30. One buzz. The briefing card: "Good morning. Health: green. Overnight: 6 tasks completed, 1 decision waiting, overnight usage nominal. Scoreboard: backups 40→11 min (merged), everything else steady." The human reads the waiting decision's approval sheet, approves, drinks coffee. Total: under a minute. The six completed tasks are listed for anyone who wants them — nobody has to. The day the briefing takes ten minutes, the design has failed — and the briefing reports its own reading time weekly to prove it hasn't.

### 2. Approving a change from the phone

14:20, on a bus, one hand on a rail. Push: "Decision waiting: photo library re-indexing." Thumb opens it. The sheet: Goal — "Make photo search instant; don't delete or move any originals." Changes — "New index object; 0 originals touched; old index kept." Judge — "11/11 checks passed. Not verified: search quality on pre-2015 photos." Usage — "light, 4 minutes, no new permissions." Reversibility — "Undo returns to state #587." One tap (small blast radius, no permissions). "Merged. Undo available on the timeline." Elapsed: ~20 seconds, one-handed — and no trust-me moment, because every fact came from the system and judge, not the requesting agent.

### 3. Undoing a bad day

19:05. Health has been amber since lunch: a merged "cleanup" fork freed disk by archiving old project objects — it passed its tests, but the human needs those objects weekly. The human finds the amber card by title, long-presses, taps **Undo to before this**. Warning: "1 later merge (backup speedup) builds on this state; it will be re-run on the restored state and re-judged, ~5 minutes." Confirm. The system steps back, re-applies the good merge on a fresh fork, re-judges it: "Restored to 11:58. Backup speedup re-merged and passing. Archived projects back." A bad day became a five-minute detour — and the lesson enters the goal template: the next cleanup task carries "weekly-used objects are not archival candidates" as a constraint.

## Key decisions

- **Decisions, not operations**: intent, approve/reject, undo — never shells or settings sprawl.
- **Fixed, system-generated approval sheet**; agent commentary fenced below; permission grants always separate and louder.
- **Push rationing by rule** — decisions above threshold, money, breakage — batched, ≤3/day, push count reported weekly.
- **Timeline as home screen**; friction proportional to blast radius; guest as a room, not a mode.
- **Agent comfort as performance**: typed versioned APIs, stable per-fork semantics, teaching errors, published judge criteria.

## Alternatives considered

- **Desktop with an agent sidebar.** Rejected: the human becomes a second operator competing with the agents, every native tool grows a human GUI, and it contradicts the locked supervisor decision.
- **Pure chat.** Rejected as the *sole* interface: good for intent, poor for comparison, approval, and history. It survives as an input channel into the structured flow.
- **Approve everything manually.** Rejected: it maximises fatigue and guarantees rubber-stamping — the strictest-looking option is the least safe in practice.
- **Auto-approve below a usage limit.** Rejected: usage is not blast radius — a zero-usage change can grant a permission or delete the wrong object. The threshold is significance (scope + permissions + reversibility), not consumption.

## How we prove it's better

- **Time-to-supervise**: median human minutes/day on briefings + decisions; target ≤5, vs. the unbounded attention cost of administering a conventional Linux.
- **Decision quality**: approvals undone within 7 days (proxy for fooled/regretted approvals); target <5%, tracked per approval-sheet version.
- **Glance test**: users shown the timeline for 2 seconds correctly state health and whether anything needs them; target ≥90% with new users.
- **Notification budget**: pushes/day and push-to-open ratio; a falling open ratio means rationing is leaking.
- **One-handed success**: approve, reject, undo completed one-handed in usability testing at ≥95% without retry.
- **Agent comfort**: platform-caused error rate, median retries per task, judge-score trend — benchmarked against the same agents driving a conventional Linux via text/CLI.

## Risks

- **Supervisor fatigue.** A system needing 15 approvals a day gets abandoned or blindly approved by week three. Mitigation: thresholds, pre-approved classes, batching — and a rising decision rate is treated as a *platform bug*, surfaced weekly.
- **Rubber-stamping.** The gravest risk: approval becomes reflex and the security boundary becomes theatre. Mitigations: friction scaling, separate permission blocks, no urgency theatre, blind-spot disclosure — plus a tripwire: if median approval dwell time falls below reading time, the system says so and raises friction automatically.
- **Timeline overwhelm.** Hundreds of cards a day would make the river a prettier log file. Mitigation: summarisation, zoom, search by intent. But the summariser becomes a trust surface — if it hides the wrong thing once, glance-trust dies — so every summary expands to the raw record in one tap.
- **Verdicts drifting from facts.** A judge summary smoothing over a failure is worse than raw logs. Verdicts are generated from structured judge results with numbers on the same screen; any mismatch is a critical bug.
- **The guest becomes the real home.** If the human lives in the Linux guest, the design has failed by exile. Guest usage time is tracked; sustained growth is roadmap input, not user error.

## Open questions

- What is the right default significance threshold for silent merges — and should it tighten automatically after any regretted approval?
- How much can the approval sheet be personalised before personalisation itself becomes a fooling vector?
- Should undoing a *permission grant* require stronger confirmation than undoing a data change, given the grant may already have been exercised?
- Does the 2-second glance test hold with dozens of concurrent tasks, or does health need different compression at scale?

## Amendment — 2026-12-13 (vision correction, doc 00)

Phantom corrected the vision the same day these proposals were written: the human is **not** a supervisor only. Per [00 — The Vision: North Star](00-vision-north-star.md), the human is a full manual user of a real desktop (Fedora / Arch+Hyprland class) *and* a supervisor of the OS's built-in AI when he chooses to be. This document's supervisor loop — ask → watch → judge → decide → undo, the time-travel view, rationed pushes — survives intact as the **oversight mode**. What is superseded is its opening premise that the supervisor interface is the whole human side and that "the moment the interface asks the human to perform an operation, the design has failed": a desktop where the human performs his own operations, well, is now a first-class requirement alongside this document, and a future companion proposal owes the desktop itself the same rigour this document gives the supervisor view. The "guest becomes the real home" failure mode above also reads differently now: the human's applications running well is a day-one requirement (served by the Linux guest), not an exile to be designed away.


**Flagged body statements (added 2026-12-13, consistency audit).** Three statements in the body above predate later decisions and are flagged here rather than rewritten: the Decide step's "approval merges exactly one fork (winner-takes-all)" predates doc 05's amended two-mode model (race vs merge queue) and doc 02's change-list commits — approvals land per that model; the Undo step's "moving the 'now' marker back" predates doc 02's three state domains — undo is domain-scoped, and user data is never rolled back; and the rejected "desktop with an agent sidebar" alternative rests on the "locked supervisor decision" that doc 00 superseded — the desktop question is decided in doc 16.