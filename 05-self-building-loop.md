# 05 — The Self-Building Loop: How the OS Improves Itself Safely

> **Status:** Proposal — load-bearing (build loop). As amended: two resolution modes; merge-queue mechanics specified in doc 20 §3.

## Summary

The self-building loop is the operating system's core process, not a development tool bolted onto it: a human expresses intent, a coordinator decomposes it into a task graph, workers each attempt the work on their own fork of the entire system state, and an external judge — tests, benchmarks, and permission rules living physically outside anything the agents can edit — scores every fork; then a reviewer model reads the winner, the human supervisor approves it, the winner becomes mainline, and losers are archived on the timeline, inspectable forever. Its defining properties: no agent grades its own work, no change reaches mainline without passing gates the changer cannot touch, every change carries a measured cost, and the builder itself (today jcode, tomorrow a native successor) is upgraded through the same loop it runs — never by modifying itself directly.

## Proposal

### The cycle

1. **Intent.** The supervisor states what they want in natural language ("make cold start of the object store under 200 ms"). Intent is recorded as a typed object on the timeline with a budget attached — maximum wall time, maximum spend — and the acceptance criteria that define success. An intent without acceptance criteria does not enter the loop.
2. **Decomposition.** A coordinator agent — in current tooling, the lead session of a jcode swarm — turns intent into a task graph: nodes with dependencies, per-node object ownership, and per-node budgets. Nodes that cannot be decomposed into independently testable units go back for re-planning, not to workers as mega-tasks. The graph is a typed artifact the judge can audit: planned versus done.
3. **Fork and attempt.** Each worker receives its own fork of the full system state — copy-on-write, so a fork costs almost nothing until it diverges. Workers run in parallel with no shared mutable state. jcode's swarm supplies the coordination layer: its server tracks which files each agent has read and notifies it when code changes underneath it. What jcode does *not* provide, and must be built custom, is fork-per-worker at the *OS state* level rather than the repository level, and the guarantee that a worker's capabilities are scoped to its graph node.
4. **Judging.** When a worker declares a node complete, its fork is frozen and handed to the external judge (below). The worker never runs the acceptance tests itself and never sees their hidden portion.
5. **Review.** Passing forks go to a reviewer model — a different model where practical, never the same session — which reads the diff as a typed change list, looking for what tests cannot: plausible-but-wrong logic, silent behavior changes outside scope, and rule violations.
6. **Approval and merge.** The supervisor sees one decision package: intent, winning change, judge scores for *all* forks (including failures), reviewer findings, and full cost. Approval is winner-takes-all: the winning fork becomes mainline; no automatic merging of divergent forks. A good idea in a losing fork is re-applied deliberately, as a fresh change on top of the winner, through the loop again.
7. **Archive and account.** Losing forks, rejected changes, judge logs, and costs are written to the timeline permanently. Every mainline state is therefore one that booted, passed, and was approved.

### The judge

The judge is a separate system, not a feature of the builder. It runs on the host, outside the OS the agents modify, and its code, tests, benchmark definitions, and permission rules live in a repository the builder accounts have no write path to — enforced by host access control, not by instructions in a prompt. It has four parts:

- **Test runner.** Builds each frozen fork in a throwaway snapshot clone, runs the acceptance tests plus the full regression suite, and reports structured failures (what failed, where, what was expected) that feed back to the coordinator.
- **Benchmark runner.** Runs the scoreboard measurements on the fork against mainline on identical hardware and tasks. Passing tests but regressing a metric beyond tolerance is a failure, not a trade-off the agent may make silently.
- **Permission checker.** Verifies the change expands no capability surface — no new network endpoints, widened access, or privileged components — unless the intent requested it and the supervisor approved it in advance.
- **Provenance recorder.** Hashes the fork, task graph, model and builder versions, and prompts, so any mainline state can be reproduced and any bad state traced to its exact producing configuration.

### The fixed benchmark task set

Improvement claims are meaningless against moving targets, so the loop maintains a frozen set of roughly twenty representative tasks — boot, fork and discard state, typed query against the object graph, build a component, recover from an induced fault — changed only by human decision, never by agents. Every candidate is measured against mainline on this set, plus the intent's acceptance tests. A held-out variant set (same tasks, different parameters and data) runs periodically: a builder that learned the benchmark instead of the system shows up as a gap between the two sets.

### Resource accounting and usage caps

Every change carries a ledger entry: tokens per agent, wall time, judge compute, model usage, forks attempted. Envelopes are enforced at three levels — per node, per intent, per day — with hard stops, not warnings. A node that exhausts its budget stops and reports; it does not borrow from a sibling. The supervisor's daily view is a usage ledger beside the timeline — attempted, shipped, usage per shipped change — so "the swarm is heavy" is a number, not a feeling. A default ceiling per intent applies even autonomously; exceeding it needs re-approval.

### Anti-gaming rules

The central hazard is a builder that optimizes the score instead of the system. The rules are structural, not honor-based:

- **Agents cannot edit tests, benchmarks, permission rules, or the judge.** No write path exists; the permission checker fails any change that even adds a file to a judge-controlled location.
- **Hidden acceptance tests.** Visible tests are a subset; the judge holds additional tests workers never see, rotated from a pool, so pattern-matching the visible suite is insufficient.
- **No test weakening by side effect.** The judge diffs the *test-relevant environment* between mainline and fork; altering fixtures, tolerances, timing thresholds, or harness behavior is rejection regardless of results.
- **Regression suite is append-only from the agents' side.** When a shipped change proves defective, the failing case is added by the judge's maintainers — never by the agent that wrote the defective change. The author of a defect does not write its examination.
- **Scoreboard changes are human-only.** Redefining what "better" means is the one loop input that can never be delegated.

### Builder versioning and self-upgrade

The builder — jcode today — is a pinned, versioned component, recorded in the provenance of every change it produces. Upgrading it is itself a change through the loop: a new version is proposed as a fork, must reproduce mainline's benchmark results on the fixed task set within tolerance, and requires supervisor approval like any privileged change. "The OS upgrades its own builder" therefore means something specific and boring: the loop can *propose, test, and stage* an upgrade, and the judge verifies the new builder before it is trusted — the builder never hot-patches itself in place, and the previous version remains selectable, so a bad upgrade is a rollback, not a bricked workshop. The same applies to coordinator prompts, swarm policy, and decomposition heuristics: all versioned artifacts, all upgraded through the loop.

## Key decisions

- **External judge on the host, outside agent edit range** — the single non-negotiable.
- **Winner-takes-all branch resolution.** No automatic merging of divergent forks; good ideas in losers are re-applied as fresh changes.
- **Fork-per-worker at OS-state level.** jcode supplies swarm coordination in a repo; the OS must supply state forking underneath it. This is the main custom component.
- **Frozen benchmark set + held-out variants**, so improvement is measured and overfitting detectable.
- **Hard budget stops at node, intent, and day level**, with per-change cost ledgers permanent on the timeline.
- **Builder pinned, upgraded only through the loop**, prior version always available for rollback.
- **Reviewer is a different model/session from the builder**; approval is a human decision package, not a rubber stamp on a green checkmark.

## Alternatives considered

- **Single agent, no swarm.** Simpler and cheaper, but no parallel exploration and no comparative judging — the judge can only say pass/fail, not "fork C beats fork A." Rejected as the primary mode; retained for small, well-understood changes.
- **Agents run the tests themselves.** Faster iteration, but collapses the anti-gaming guarantees: the entity being measured controls the measurement environment. Rejected.
- **True automatic merging of forks.** Preserves parallel work on disjoint subsystems, but semantic merging of whole system states is unsolved and a silent-corruption risk. Winner-takes-all plus deliberate re-application is slower and provably safer.
- **Free builder self-modification (self-dev without the loop).** jcode can modify its own source; allowing that in place, ungated, makes provenance and rollback meaningless. Rejected — self-modification only as a proposal inside the loop.
- **Human reviews every line.** Safest per change, does not scale, and supervisor attention is the scarcest resource in the system. Replaced by judge + reviewer + decision package, with line-level review on demand.

## How we prove it's better

- **Fixed-task scoreboard, mainline vs Linux baseline:** for tasks both systems can perform, publish time-to-complete, cost, and failure rate. The loop's claim is narrower and stronger than "the OS is better": *changes ship faster, with fewer regressions reaching mainline, at a known cost.*
- **Regression escape rate:** defects found after merge per hundred shipped changes, vs the same builders working without the judge conventionally.
- **Gaming detection rate:** seeded-defect exercises — deliberately flawed changes and weakened tests submitted periodically; the judge must catch a defined fraction or the loop is considered broken.
- **Rollback drill:** measured time from "this mainline state is bad" to restored prior state, rehearsed on a schedule.
- **Cost per shipped change** trending down (or capability per unit cost up) across a quarter, from the ledger — the loop must demonstrably learn, not just run.

## Risks

- **Runaway swarms.** Decomposition can recurse — workers spawning workers, forks multiplying. Mitigated by the coordinator's concurrency cap, per-node envelopes, and a global in-flight fork limit enforced by the host, not by the coordinator's good judgment.
- **Usage explosions.** Parallel attempts multiply usage linearly with forks. Mitigated by hard envelope stops and an early-exit rule: once a fork passes all gates with margin, remaining forks for that intent are cancelled rather than run to completion for completeness' sake.
- **Plausible-but-wrong changes.** The most dangerous failure: code that passes tests, reads well to the reviewer, and is subtly wrong in a case nobody tested. Held-out tests, the append-only regression suite, and provenance-based bisection reduce it — never eliminate it. It is the honest reason human approval remains in the loop.
- **Judge rot.** If the suites stop representing reality, the loop optimizes a fiction with great confidence. Mitigated by human ownership of the scoreboard and periodic held-out re-baselining.
- **Correlated failure.** Builder and reviewer may share blind spots if from the same model family. Mitigated by preferring different families for the two roles where cost allows.
- **Fork sprawl.** Thousands of archived losers become noise. Mitigated by retention policy: full artifacts for winners and near-misses, summaries plus hashes for the rest.

## Open questions

- What fork limits does the target hardware sustain before judge throughput, not agent count, becomes the bottleneck?
- How large can the benchmark set grow before judging cost dominates building cost — and what is the right judging cadence (every fork, or every merged change plus spot checks)?
- Which decisions should graduate from human approval to standing approval once the loop has a track record — and what track record, measured how, earns that?
- When builder and reviewer disagree and tests pass, what is the escalation path — a third model, human line review, or default to reject?
- How are prompts and swarm policy attributed when a regression traces back not to code but to a coordinator instruction?


---

## Amendment 2026-12-13 — external review fixes (see doc 13)

1. **Two resolution modes, chosen per task by the coordinator.** The original text applied winner-takes-all to everything; that only fits one of the two ways work is actually split.
   - *Race mode* — several workers attempt the **same** task independently. Winner-takes-all applies exactly as described above: judge scores all forks, one winner, losers archived and minable.
   - *Decomposition mode* — the coordinator splits a task into **complementary pieces** owned by different workers. There is no single winner. Finished pieces enter a **merge queue**: integrated onto mainline one at a time, in dependency order, with the judge re-run after each integration. A piece that breaks the integrated result is bounced back to its worker with the failure attached; the queue never integrates two pieces simultaneously.
2. **Forks never perform irreversible external effects.** A fork's view of the outside world is recorded or mocked: an email a fork "sends" is captured, an order it "places" is simulated, a trade it "executes" is paper-only. Real effects are issued only from mainline, only after the winning change is approved, and are listed on the approval sheet as effects that *will* happen — because once they happen, no rollback in this design can undo them.
