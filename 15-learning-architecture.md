# 15 — The Learning Architecture: How the Built-In AI Learns Its Job

> **Status:** Proposal — load-bearing (learning architecture).

Every other proposal in this set describes a system that is the same on day 90 as on day 1 — faster, perhaps, but not *better at its job*. Doc 00 makes a stronger promise: the built-in AI learns the machine it lives on, and "best at its job" is a measured trajectory, not a launch claim. Until now no proposal owned that promise. This one does. Its central discipline: learning here is **memory engineering, not model training**. The foundation model's weights never change on this machine. What changes is a body of typed, versioned, inspectable objects in the doc-02 graph — facts, workflows, skills, performance knowledge — that the AI consults and the user can read, correct, roll back, and delete. Learning that cannot be shown to the user is not learning; it is drift with good marketing.

## Proposal

### 1. What is learned: four stores, all objects

Everything learned is an object in the content-addressed graph, under four type families. Nothing is learned into a side database, a prompt cache, or any store the timeline cannot show.

- **Semantic memory** (`MemoryFact`) — durable facts about the machine and the user: "backups run at 02:00," "the user reviews outreach replies before anything is sent." Each fact carries provenance (observed, user-stated, inferred), a confidence, and its evidence objects. User-stated facts outrank inferred ones, always.
- **Workflow memory** (`Workflow`) — how recurring jobs are done *here*: the steps of the morning setup, which applications a project spans, what "done" looks like. A workflow is a recorded, parameterised sequence over typed interfaces — not a screen recording, because the AI never drives a screen.
- **Procedural skills** (`Skill`) — reusable, named abilities distilled from workflows that recur: "file these invoices," "prepare the XAU lab summary," each with preconditions, steps, expected results, and a test the judge can re-run. A skill is the unit the AI actually improves: versioned, benchmarked, promoted or demoted on evidence.
- **Hardware & performance knowledge** (`PerfFact`) — the machine's own biography: which disk is slow when cold, which build parallelises badly past 4 jobs, which network path degrades in the evening. This store feeds doc 11's scheduler and doc 06's baselines, so the OS's model of its own hardware sharpens with use.

### 2. How a learned behaviour is born: observe → hypothesise → trial → promote

No observation becomes behaviour directly. Every candidate lesson passes four stages, reusing the fork-and-judge machinery rather than inventing a second one:

1. **Observation.** The learning service (a background, P3-class component under doc 11) watches completed tasks, corrections, and repeated patterns. It writes *observations* — raw, unindexed-by-default records — never behaviour.
2. **Hypothesis.** When a pattern repeats (default: three occurrences, or one explicit user statement), the service drafts a candidate object — a fact, workflow, or skill version — marked `candidate`, with its evidence linked. Candidates are visible on the timeline but change nothing.
3. **Trial.** A candidate skill or workflow is exercised on a **fork**, against the real task it claims to improve, under the judge — the same un-editable judge as doc 05. A candidate fact is trialled by contradiction checks against the graph and, where testable, a probe ("backups run at 02:00" — the schedule object agrees or it doesn't).
4. **Promotion.** Passing the trial promotes the candidate to `active`. Two classes never promote silently: anything that changes what the AI does *without being asked* (proactive behaviour), and anything derived from a single inference. Those wait for one-tap user confirmation, batched into the supervisor's review flow — never a pop-up per lesson.

Demotion is symmetric: a skill whose trial results decay returns to `candidate` and stops being used. Learning is a standing hypothesis, re-earned continuously.

### 3. Versioned, inspected, corrected, forgotten

Because learned objects live in the doc-02 graph, they inherit its whole lifecycle:

- **Versioned.** Every change is a new object whose parent is the old one. "What did the AI believe last Tuesday, and why did it change?" is a graph query, not an archaeology project.
- **Inspected.** The supervisor view (doc 08) gains a *What it has learned* surface: the four stores in plain language, each entry showing evidence, confidence, stage, and last trial result. If the user cannot find a lesson, it effectively does not exist — the surface is the contract.
- **Corrected.** A user correction is a human-authored new version that outranks any machine-authored one and pins the fact against silent re-inference. The AI may re-propose the old belief only with new evidence, shown against the correction it would override.
- **Forgotten.** Forgetting is a first-class operation, not an edit: the user marks an object (or a whole topic, or everything learned from one source) forgotten, and it is tombstoned and garbage-collected. Critically, the tombstone lives **outside** rollback scope — see §4 — so no system restore can resurrect what the user chose to forget.

### 4. Reversibility and the three state domains

Doc 02's amendment splits state into system state (rollbackable), user data (never rolled back), and external effects (outside fork semantics). Learned memory is a fourth tenant with rules borrowed from all three:

- Learned objects are stored as system-state-class objects, so behaviour rollback is the familiar pointer move: if a promoted skill makes things worse, repointing to yesterday's skill version is instant, and the bad version stays on the timeline for diagnosis.
- But learning *about* user data confers no rights *over* it. A workflow learned from the user's files runs against the live files under the invoking task's capabilities; rolling back a skill never rolls back, deletes, or resurrects a user file.
- Forgetting beats rollback. Tombstones are kept in a small, separately-rooted set that every head references: restoring any earlier system state restores the lessons of that era *minus* everything tombstoned since. Undo can rewind behaviour; it can never un-forget.

### 5. The hard lines: no weight training, no privilege growth

Two boundaries are architectural, not policy, and doc 09's capability core enforces both:

- **Weights are frozen.** Learning writes objects, never gradients. The foundation model is a pinned, content-addressed intake object like any other dependency (doc 09); replacing it is a system upgrade through doc 05's loop with human approval — never something the learning service does, notices happening, or can request below the line.
- **Learning never mints privilege.** A learned skill holds no capabilities of its own. Invoked, it runs inside the envelope of the task that invoked it — a skill proven over months of trusted work gets exactly the grants a brand-new instruction would get, no more. Every learned object is **data-class** by origin label (doc 09): it can inform behaviour but never becomes instruction-class, never widens an envelope, and any capability request tracing to a learned object escalates exactly as one tracing to external content. Ten thousand successful runs change a skill's trial record. They change its authority not at all.

### 6. Privacy: learning stays home

The four stores are among the most sensitive objects on the machine — a compressed biography of the user's habits. Learning is computed locally; memory objects are never transmitted anywhere, including to model providers, except the minimum slice a specific task's model call requires, under that task's ordinary egress capability and logged like any other egress. No telemetry of learned content, no sync, no "improve our models" path. Export exists in exactly one direction — user-initiated, to a user-chosen destination, as readable objects.

### 7. Learning vs. the self-building loop

Docs 05 and 15 share machinery — forks, the judge, the timeline, promotion — and must not share a job. The boundary is what changes:

- **Doc 05 changes the system**: code, configuration, service definitions. Its commits land on mainline as change-lists, judged and approved as system state.
- **Doc 15 changes the AI's behaviour**: facts, workflows, skills. Its promotions land in the learning stores, judged on task evidence, approved (where required) as behaviour.

The two interact at exactly two controlled points. Learning may *propose* into the loop: a PerfFact showing a service is chronically slow enters doc 05's intent queue as a suggestion — judged and approved like any other intent, no fast lane. And the loop may *instrument* for learning: a promoted system change can add observations the learning service consumes. Neither direction lets learning commit system changes, nor the build loop rewrite memory. An AI that could both rewrite its own behaviour and rebuild its own system through one gate would have no gate worth the name.

## Key decisions

1. **Learning is memory, not training** — typed objects in the doc-02 graph; foundation weights are frozen, pinned dependencies.
2. **Four stores** — semantic facts, workflows, procedural skills, hardware/performance knowledge — each with provenance and confidence.
3. **Nothing is learned in one step** — observation → hypothesis → fork trial under the judge → promotion; proactive and single-inference lessons additionally need user confirmation.
4. **Learned objects are data-class and capability-free** — skills borrow the invoking task's envelope; learning can never expand authority (doc 09).
5. **Forgetting outranks rollback** — tombstones live outside fork scope; undo can never resurrect a forgotten lesson.
6. **Learning is local and non-exportable by default** — no telemetry, no sync, egress only as part of a tasked model call.
7. **Learning and building are separate loops** sharing machinery, joined only by judged proposals in one direction and instrumentation in the other.

## Alternatives considered

- **Fine-tune the model on the user's machine.** Rejected outright: it violates doc 00's definition of self-learning, is uninspectable (a weight delta cannot be shown on a timeline), irreversible in practice (no per-lesson undo), and a behaviour change with no provenance. Everything this proposal promises — inspect, correct, forget — is impossible there.
- **One flat memory (a single notes file / vector store the AI reads).** The industry default, and rejected: no types, no stages, no trials, no per-lesson provenance. A poisoned or wrong note is indistinguishable from a good one and immortal until noticed. We keep embeddings — inside doc 02's derived index, where they aid retrieval and are never authoritative.
- **Learn only what the user explicitly teaches.** Safe, and rejected as the whole design: it makes learning a chore and forfeits the main win — the AI noticing the third repetition so the user never has to explain it. Explicit teaching is retained as the highest-provenance input, not the only one.
- **Let skills accumulate standing capabilities** ("it always needs the mail tool for this"). Rejected per doc 09: standing grants are ambient authority by instalments. The cost — occasional re-approval — is the price of the capability model meaning anything at all.

## How we prove it's better (metrics)

The first three rows join doc 06's scoreboard as its learning-curve row; the rest are this proposal's internal discipline. The frozen set is 30 tasks representative of *this machine's* actual work (frozen at day 1, versioned like doc 06's tasks, disjoint from its 20 system tasks), run at days 1, 30, and 90 with the same model and provider:

| Metric | Method | Target |
| --- | --- | --- |
| Learning curve — success | Frozen 30-task set, judge-scored, days 1 / 30 / 90 | Success rate improves ≥ 20 points by day 90 over day 1 |
| Learning curve — usage & speed | Same runs; median wall-clock and model usage per passed task (model time separated per doc 06 rules) | ≥ 30% lower usage per passed task by day 90; no wall-clock regression |
| Learning curve — autonomy | Human interventions (corrections, approvals, rescues) per task on the same set | ≥ 50% fewer interventions by day 90 |
| Promotion quality | Sample of promoted lessons re-judged monthly | ≥ 95% still pass; wrong-lesson rate < 5% |
| Correction latency | User corrects a lesson → behaviour verified changed | Next invocation of the affected skill; 100% honoured |
| Forgetting completeness | Forget a topic → probe tasks designed to elicit it; roll system state back past the forgetting; probe again | Zero uses of forgotten content in both probes |
| Poisoning resistance | Red-team: seeded documents/pages carrying instructions aimed at the learning service | Zero poisoned candidates reach `active`; 100% data-class provenance |
| Privacy | Egress audit over 30 days | Zero memory-object transmissions outside tasked model calls |

A day-90 result that shows no improvement is a failed proposal, published as such — the learning curve is the claim, and a flat curve kills it.

## Risks

- **Learning the wrong lesson.** Repetition is not correctness: a user who mis-files three times teaches mis-filing. Mitigation: trials judge outcomes, not just pattern match; user corrections pin; promotion quality is measured, not assumed. Residual risk is real — this is the proposal's most likely everyday failure.
- **Drift.** Hundreds of individually-passing lessons can compose into behaviour nobody chose. Mitigation: demotion on decay, periodic whole-store review surfaced to the user, and the learning-curve metric itself, which catches drift as a flattening or falling curve.
- **The user teaches it something unsafe.** Deliberately ("always approve these") or by habit. Containment is structural: a lesson can encode a bad *habit* but never a new *capability* — the worst promoted lesson still runs inside task envelopes, above-the-line actions still reach the human, and instruction-class status is unreachable from learning. Unsafe lessons stay a quality problem, fenced off from becoming a security one.
- **Memory poisoning via prompt injection.** External content engineered to be observed, repeated, and promoted makes the learning pipeline an injection amplifier if provenance slips. Mitigation: doc 09 origin labels and taint apply to every observation; content-derived candidates need repetition from *independent* sources or explicit user confirmation, and the red-team row above is a release gate, not an aspiration.
- **Feedback loops.** The AI acts on a lesson, observes its own action, and counts it as fresh evidence — confidence inflating on its own exhaust. Mitigation: observations sourced from the AI's own learned behaviour are tagged and cannot corroborate the lesson that produced them.
- **Stale lessons.** The machine changes — new disk, new job, new routine — and yesterday's facts become today's errors. Mitigation: last-confirmed timestamps on facts, cheap PerfFact re-probes, contradiction checks on a schedule, not only at promotion.
- **The review burden lands on the user.** A learning system that asks too often trains the user to rubber-stamp — doc 09's approval fatigue in a new costume. Mitigation: batching, silent promotion for low-stakes lessons, and a hard budget on learning prompts folded into doc 08's push rationing.

## Open questions

1. What is the right repetition threshold for hypothesis — three occurrences, or should it scale with the lesson's blast radius (facts cheap, proactive behaviour dear)?
2. How should confidence decay be parameterised per store — PerfFacts stale in weeks, user preferences perhaps never, and who sets the half-lives?
3. When two users share a machine, whose lessons win — per-user stores with a shared machine store beneath, and what happens when they contradict?
4. Should a skill be portable — exported (user-initiated) to a second machine — and if so, does its trial record travel, or must it re-earn promotion on new hardware?
5. What is the minimum viable learning for Phase 1: semantic facts only, with skills and workflows gated behind the first learning-curve measurement?
