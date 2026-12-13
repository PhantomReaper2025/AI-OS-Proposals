# MP-03 — Self-Building Loop, Judge & Merge Queue

> **Status:** Research decision document. Authority: doc 00 wins every conflict; doc 05 as amended (two resolution modes; forks get mocked/recorded external effects only) and doc 20 §1, §3, §7 override original text. No money figures — envelopes are Phantom's; this document speaks in tokens, milliseconds, forks, and judge-minutes.
> **Scope:** Decides doc 05's five open questions with evidence, and specifies what doc 17 found missing: merge-queue mechanics, coordinator state machine, verdict object.

## 0. The loop in one paragraph

Intent (typed, acceptance criteria, token/ms envelope) → coordinator decomposes into a task DAG → each node runs on its own sandboxed fork with attenuated capabilities and mocked external effects → fork freezes → host-resident judge (tests, benchmarks, permission checker, provenance recorder) issues a signed verdict → different-family reviewer reads the typed change-list → **race mode** (same task, N attempts, winner-takes-all) or **decomposition mode** (complementary pieces, merge queue, re-judging per integration) → human or standing approval → atomic promotion of the mainline head → archive. No agent grades its own work; no un-judged root becomes mainline; no fork emits a real external effect (doc 20 §7 invariants 2–3).

## 1. Fork limits and the judge-throughput bottleneck

### Evidence

- **Firecracker microVMs:** boot <125 ms, <5 MiB VMM overhead per VM, up to 150 creations/second/host — hardware isolation at near-container density (https://firecracker-microvm.github.io/).
- **gVisor:** a Sentry-contained syscall costs ~800 ns vs ~70 ns native; Ant Group reports 70% of production apps at <1% overhead, but independent measurement shows ~5.8× on nginx and 10–12× on small TCP round-trips — the tax lands hardest on syscall-dense work (https://gvisor.dev/blog/2021/12/02/running-gvisor-in-production-at-scale-in-ant/ ; https://www.mtclinton.com/posts/a-tour-of-the-gvisor-front/).
- **Wasmtime/WASM:** copy-on-write memory images + pooling allocator cut one measured module's instantiation from 3.14 ms p50 to 0.09 ms; the Bytecode Alliance's canonical figure is ~5 µs for a large module. WASM forks are orders of magnitude cheaper than microVMs — but a component is not an OS-state fork: no kernel, no drivers, no arbitrary binaries (https://www.webassembly-wasm.com/production-wasm-workloads-and-deployment/serverless-and-edge-deployment/cold-start-characteristics-of-server-side-wasm/).

**Fork creation is never the bottleneck; judging is** — minutes of build + tests + benchmarks per fork vs milliseconds to create it. Uber's SubmitQueue exists because verification is the contended resource; its 2025 enhancements cut CI usage ~53% by *not running* low-value speculative builds (https://www.uber.com/do/en/blog/bypassing-large-diffs-in-submitqueue). Queueing arithmetic confirms it: a serial judge at utilisation u = λT has mean wait u/(2(1−u))·T — 4.5T at u=0.9, unbounded at u≥1; speculation depth D and batch size B help only while batch failure rate q = 1−(1−p)^B keeps q·D well under 1 (https://www.agskills.dev/mblode/agent-skills/ci-speedup?file=references%2Fmerge-path.md).

### DECISION

1. **Two sandbox tiers, matched to trust.** Unpromoted agent code and anything executing external content runs in Firecracker microVMs (Phase 1: doc 20 §3's NixOS VM, one per worker). Judge-promoted components may run as WASM components — the cheap tier is *earned by promotion* (doc 09's draft/tested/proven tiers). gVisor is rejected as primary tier: its penalty lands on the builds and test runs the loop executes most, for weaker isolation than Firecracker.
2. **Phase 1 caps (host-enforced, not coordinator-enforced):** 4 workers in flight (doc 20 §3), 8 live forks total (4 running + 4 frozen awaiting judgment), 2 concurrent judge lanes, merge-queue window W = 4 (§6). Tune only against measured judge utilisation; target u ≈ 0.6–0.75. If u > 0.85 sustained over a day, reduce race width before increasing queue depth.
3. **Early-exit is mandatory:** once a race fork passes all gates with margin, sibling forks are cancelled mid-flight, not run to completion.
4. **Admission control:** an intent whose estimated judge-minutes exceed the day's remaining judge envelope queues whole, never partially — partial admission is how queues thrash (§6).

**Confidence: High** on tiering and judge-as-bottleneck; **Medium** on exact caps (starting values, not derived constants). **Falsifier:** if Phase 1 shows judge u <0.4 at 4 workers with fork/snapshot time dominating end-to-end latency, the bottleneck claim is wrong for this workload; re-derive caps from the measured profile before Phase 2.

## 2. Judging cadence and benchmark-set growth

### Evidence

Models score ~3× better on SWE-bench Verified than on contamination-resistant sets (BeetleBox, SWE-rebench) and ~6× better at localising edited files given deliberately insufficient context — memorisation, not reasoning (https://arxiv.org/html/2512.10218). BenchChecker found filtering contaminated samples drops reported resolution rates >20% relative; OpenAI stopped reporting Verified scores over contamination (https://arxiv.org/html/2610.19447). A separate audit found flawed tests in ≥59.4% of 138 hard Verified problems — the benchmark was not only memorised, it was partly *wrong*. Lessons: (a) any fixed, visible, repeatedly-run set will be optimised against, by selection pressure across thousands of iterations even if no agent "cheats"; (b) test quality is an independent failure mode; (c) the working defence is structural — fresh tasks plus a never-disclosed held-out set, with the visible/held-out *gap* as the contamination signal.

### DECISION

1. **Cadence — judge every fork, tier the suites.** Every fork gets the *fast gate* (build, node acceptance tests, permission check, targeted regression). The *full gate* (entire regression suite + full scoreboard) runs on every race winner pre-approval, every merge-queue integration (§6), and nightly against mainline itself. Per-fork benchmarks cover affected rows only.
2. **Three partitions, permanently separated.** *Visible* (~20 frozen tasks, doc 05) for gates. *Held-out* (≥20, same families, different parameters/data): judge-only, never in any builder/reviewer prompt, run at full gate and weekly against mainline; a visible-vs-held-out gap >10 points triggers a contamination investigation and freezes standing approvals (§3). *Fresh*: every post-merge defect and human correction becomes a candidate task, authored by judge maintainers — never by the agent whose change failed (doc 05) — entering held-out first, graduating to visible only by human decision.
3. **Growth by accretion from failures, not bulk authoring.** Cap: when full-gate judge time exceeds 35% of total loop compute over a rolling week, growth pauses and maintainers retire or tier-down low-information tasks (100% pass for 90 days ≈ zero signal → weekly-only). Set changes are human-only, versioned, and recorded in every verdict (§7).
**Confidence: High** on partitions and gap-as-signal; **Medium** on the 10-point and 35% thresholds (calibrate on Phase 1 data). **Falsifier:** if after 6 months the gap never exceeds noise while post-merge defects stay flat as the visible set is optimised, contamination pressure on a private task set is lower than the SWE-bench evidence predicts; rotation may relax to monthly. If the gap appears, the structure is vindicated and must not be relaxed.

## 3. Standing-approval graduation criteria

### Evidence

Autonomy frameworks converge on 5–6 SAE-style levels; production systems cluster at supervised levels, full autonomy is deemed unsafe for enterprise deployment, and the operative pattern is *bounded autonomy* — wide latitude inside machine-enforceable fences, mandatory escalation at the boundary (https://zylos.ai/research/2026-03-28-ai-agent-autonomy-levels-taxonomy-trust-calibration/). The most useful field report runs graduated autonomy *per action scope* (Observe → Recommend → Approve → Autopilot): out-of-envelope actions are *demoted* to approval rather than blocked, and the **reversion rate** (autonomous actions a human later undoes) is the single promotion/demotion signal — promote below a few percent, demote automatically on a spike (https://dev.to/william_jin_d9f49c3ea519e/graduated-autonomy-the-design-pattern-that-made-our-ai-agent-safe-to-run-in-production-11el). Autonomy is a ratchet: it rises *unless a failure triggers rollback to a more restricted phase* (https://getnybble.com/stack/tracks/autonomous-agents/1). Warning: experienced users auto-approve more (20% → 40%+) yet interrupt more — approval *rate* is not evidence of quality; only outcomes are.

### DECISION

Standing approval is granted **per change class** — the tuple (object-type set, action set, max diff size, capability delta = none) — never globally. Anything outside every graduated class defaults to per-change human approval; unrecognised actions demote rather than block.

| Stage | Rule | Entry requirement |
|---|---|---|
| S0 Always approve | Human approves every change | Default for all classes |
| S1 Batched approval | Human approves a daily bundle | ≥30 consecutive judged passes, 0 post-merge defects, 0 permission flags |
| S2 Standing, post-hoc review | Promotes on judge+reviewer pass; human reviews within 24 h; any reversal demotes to S0 | ≥100 changes at S1, reversal rate <2%, regression escapes <1 per 100 |
| S3 Standing, sampled review | As S2, human samples ≥10% | ≥300 changes at S2, reversal rate <1%, zero severity-1 escapes in trailing 200 |

**Never graduable:** capability-surface expansion; judge/test/benchmark/policy changes; builder/coordinator upgrades; external-effect definitions; anything touching the vault, signing keys, or capability core (doc 09's above-the-line list). **Automatic demotion** to S0 on one severity-1 escape, a held-out gap event (§2), or reversal rate >5% over any rolling 50 changes. All graduations/demotions are audit-log events with counts attached.

**Confidence: High** on per-class scoping, demote-on-spike, hard exclusions; **Medium** on the 30/100/300 counts (conservative starts, consistent with the "few percent reversion" field evidence). **Falsifier:** if a class with >300 clean changes produces a severity-1 escape whose cause was in principle visible to per-change human review, the ladder's premise fails for that class type; it joins the hard-exclusion list.

## 4. Builder/reviewer disagreement escalation

### Evidence

LLM judges carry systematic biases: position bias (verdicts flip when answer order swaps), verbosity bias, and self-enhancement — GPT-4 as judge favoured its own outputs by ~10% win rate (Zheng et al. 2023); Panickssery et al. showed self-preference scales with self-recognition. A same-family reviewer has *correlated blind spots*: blind to exactly the errors the builder makes (https://hub.cissychen.com/ai-ml/llm-as-judge-day54.en.html). Different-family panels dilute bias, and their disagreement is informative triage: consensus is cheap positive evidence; a split means the question is hard, underspecified, or context-asymmetric. Majority vote alone fails (panels share training biases and can be identically wrong); a rubric-based judge citing evidence against the artefacts outperforms head-counting (https://backgrind.com/blog/llm-as-judge-consensus-coding/ ; https://orq.ai/blog/llm-juries-in-practice).

### DECISION

Tests outrank models at every rung — no model overrides a deterministic gate.

- **Rung 0 — gates fail:** rejected. No escalation exists; a reviewer cannot talk a red gate green.
- **Rung 1 — gates pass, reviewer approves:** proceeds to approval (§3).
- **Rung 2 — gates pass, reviewer flags a blocker:** returned to the builder *once* with a typed objection list (each cites an object and a checkable claim). Builder revises or rebuts with evidence. One round only — open-ended debate has no convergence guarantee.
- **Rung 3 — disagreement persists:** a third model, different family than *both* builder and reviewer, adjudicates with artefact access under a rubric (correctness; scope discipline; capability delta), ruling per-objection: sustained / overruled, with citations.
- **Rung 4 — any blocker sustained, adjudicator confidence low, or the class is hard-excluded (§3):** the package goes to the human with all three positions. Absent a human decision, **default is reject**: fork archived, intent returned to the coordinator for re-decomposition.

Reviewer and adjudicator are never the builder's family where a second family exists (hard rule). Pairwise comparisons are order-symmetrised: a verdict that flips with order is recorded as *no verdict* and escalates. Disagreement rate per builder/reviewer pair is tracked — ~0 is as suspicious (correlated capture) as constant deadlock.

**Confidence: High** on family separation, one-rebuttal limit, default-reject; **Medium** on adjudicator reliability (least-evidenced rung — hence it cannot finally decide hard-exclusion classes). **Falsifier:** if Phase 1 logs show humans reversing the adjudicator's sustained-objection rulings >40% of the time, Rung 3 is net-negative; remove it and escalate Rung 2 disagreements directly to humans.

## 5. Prompt/policy attribution and provenance

### Evidence

SLSA grades build integrity L0–L3: L1 provenance exists, L2 provenance is *signed by the build platform*, L3 adds a hardened, isolated builder whose signing material user steps cannot reach. Provenance is an in-toto attestation: a Statement with `subject` (digests), `predicateType` (`https://slsa.dev/provenance/v1`), and a `predicate` split into `buildDefinition` and `runDetails`, in a DSSE envelope (https://www.cvespy.com/guides/slsa ; https://notes.darshanraul.me/DevOps/devsecops/stage3-deploy/14-supply-chain-attestations). Doc 05's judge is exactly an L3 builder. The gap: doc 05 hashes "versions and prompts" with no standard structure and no procedure for when the *prompt* was the defect.

### DECISION

1. **Every verdict and promotion emits an in-toto Statement** (DSSE-enveloped, judge-signed) extending SLSA provenance (§7): `buildDefinition` carries task-graph and intent hashes plus *content hashes* of the coordinator prompt template, swarm policy, builder version, and model identifiers; `resolvedDependencies` carries the base root hash and all input object hashes; `runDetails` carries judge and benchmark-set versions.
2. **Prompts and policy are versioned artefacts**; verdicts cite them *by hash*, so any mainline state names the exact prompt bytes that produced it.
3. **Attribution procedure** (post-merge regression): (a) bisect mainline by root hash to the promoting verdict; (b) if the diff is sound under the current judge but its prompt/policy hash differs from the prior known-good run of that task class, that change is the suspect; (c) replay the task graph on a fork with the suspect hash replaced by its predecessor — non-reproduction confirms attribution; (d) the fix is a change *to that artefact* through the loop (hard-exclusion class, always human-approved), and the case enters the fresh set (§2). Attribution outcome (code / prompt / policy / judge / environment) is a mandatory field; the quarterly histogram shows where loop defects actually live.
4. **Target SLSA Build L3 equivalence for promotions from Phase 1** — not as later hardening. Draft forks stay L0/L1 (unsigned, disposable) per doc 09's tiers; only promotions need L3.

**Confidence: High** — adoption of a mature standard, not invention. **Falsifier:** if replay proves non-deterministic in practice (model nondeterminism defeats variable isolation), attribution falls back to statistical form — outcome rates per prompt hash across many runs. Provenance recording itself is not optional; only the replay method is.

## 6. The merge queue — full mechanics (the doc 17 gap)

Doc 17's fair point: doc 05's amendment *names* the queue but specifies none of its mechanics. Below: the mechanics of the production systems that solved this, adapted from commits-on-a-branch to change-lists-on-a-typed-object-graph.

### What production systems teach

- **Zuul** (OpenStack): changes queue in approval order; the job for B tests main+A+B, for C main+A+B+C, all in parallel *as if serial*. If C fails, A and B still merge; C drops and D, E re-test without it. Cross-project dependencies form an explicit per-change DAG. Cost is controlled by a **pipeline window** — only the first W changes run jobs — sized TCP-style: grow on success, shrink on failure (https://www.zuul-ci.org/docs/zuul/9.0.0/gating.html).
- **GitHub merge queue:** same speculative groups, configurable batch and build concurrency (1–100); on failure the offender is ejected and groups behind it rebuild (https://moderngitacademy.com/github/pull-requests/merge-queues/). Post-mortems add the sharp lesson: *every queue mutation restarts every in-flight build*, and ejection loops — re-queueing an entry whose own-branch green was measured against a stale base — can stall a queue for hours with everyone acting reasonably (https://www.meshweaver.cloud/Doc/Architecture/MergeQueueMechanics).
- **Uber SubmitQueue:** a **conflict graph** (changes with disjoint build targets are independent and need no ordering against each other) plus **probabilistic speculation** (predict pass probability and cost; speculate only above a threshold). Its bypass result: a change whose outcome is identical on *every* speculation path around a slow predecessor may land out of order safely — a 74% wait-time improvement for small changes blocked behind large ones (https://www.uber.com/do/en/blog/bypassing-large-diffs-in-submitqueue ; https://blog.acolyer.org/2019/04/18/keeping-master-green-at-scale/).
- **Sapling/EdenFS** (Meta) contributes identity: stacked diffs as first-class ordered units, and a **change ID stable across rewrites**, separate from the content hash — so a queue rebase preserves a piece's identity, review history, and verdict lineage (https://github.com/cloudstreet-dev/what-we-lost-when-Git-won/blob/HEAD/src/ch25-sapling.md).

### The specified algorithm

**Objects.** A *piece* P = {piece_id (stable, Sapling-style), intent_id, task_node_id, base_root_hash, change_list, declared_deps, declared_effects (mocked only), capability_delta, judge_verdict_ref}. Queue state lives in the host-side coordinator (§8), never in a worker.

**Dependency tracking — two kinds.** *Declared deps* come from the task DAG; the coordinator topologically sorts, and a cycle rejects the decomposition. *Discovered conflicts* are computed at enqueue by intersecting change-lists at object granularity: disjoint sets ⇒ **independent** pieces in parallel lanes (SubmitQueue's conflict graph); a shared object ⇒ **ordered**, even if textual diffs merge cleanly — semantic interference (rename vs new caller) is visible to the judge only in combination.

**Speculative execution.** Per lane, window W (default 4; +1 per clean drain, halve on ejection, floor 1, ceiling 8). The judge concurrently tests *prefix states*: prefix_k = integrated root + pieces 1..k — Zuul's construction on root hashes.

**Conflict detection at three points:** (1) enqueue — the change-list must apply cleanly to the current integrated root, else immediate bounce naming the conflicting objects; (2) prefix test — failure localises interference the static check missed; (3) rebase-on-ejection — surviving pieces re-apply to the new root; failure bounces the piece to its worker with the conflict attached.

**Atomic promotion.** Mainline head is a single host-held pointer to a root hash. Promotion is a compare-and-swap `head: R_old → R_new`, executed only by the judge/coordinator pair, only on a PASS verdict for R_new *as a complete state*, recorded as one audit entry {R_old, R_new, verdict hash}. No partial promotion: pieces integrate onto a *queue-local integrated root* (invisible as mainline); the intent promotes atomically when its final root passes the full gate — doc 20 §3's rule, made mechanical. Race mode uses the same CAS for the winning fork.

**Breakage recovery.** When prefix_k fails and prefixes <k pass: (1) pieces 1..k−1 stand confirmed on this base; (2) piece k is **ejected** — its worker receives the full verdict. Attribution: one judge run of k alone on the integrated root; pass-alone + fail-in-prefix = *interaction failure*, charged to the pair, and the coordinator must re-decompose or re-order before either re-queues; (3) prefixes >k rebuild without k, reusing cached results where hashes are unchanged; a **quiet-window rule** (no enqueues or re-queues into the lane until one full cycle completes) blunts the restart pathology; (4) **anti-loop guards:** twice ejected on the same check ⇒ barred until its change-list hash changes (stale-base green is not evidence); three ejections ⇒ back to the coordinator; a lane ejecting in three consecutive windows drops W to 1 until it drains cleanly.

**Flakes.** A failure classified as flake (identical prefix passes on re-run) does not eject; it is logged against the test, and a test crossing a flake-rate threshold is quarantined — inside a queue, flakes tax every entry behind them.

## 7. The judge: placement, un-editability, verdict object

**Placement.** Host-resident, outside every agent VM/fork, in its own trust domain (docs 20 §1, 09). Phase 1: a host process owning (a) judge code and test/benchmark stores — *absent*, not merely read-only, from every guest mount namespace; (b) the append-only verdict store; (c) the signing key. Agents reach it via one narrow authenticated channel: submit {fork_root_hash, change_list_hash} → receive verdict. No agent credential, path, or capability names judge code, judge data, or the head pointer. A fork whose change-list touches a judge-controlled namespace is an automatic FAIL before tests run (doc 05).

**Signing and key custody** (deciding doc 09 open question 4 here). Verdicts and promotions are signed with a host-held key — TPM/enclave-backed where available, else a key file readable only by the judge process, present in no guest image; the capability core verifies at grant/promotion time. Keys are versioned (`judge_key_id` per verdict); rotation is human-approved, above-the-line, old keys staying verify-only. Suspected compromise *freezes all promotions* (forks keep accumulating) until rotation completes.

**Verdict object.** One verdict per (fork_root_hash, judge_run); immutable; a re-run creates a superseding verdict by reference, never an edit.

| Field | Content |
|---|---|
| `verdict_id`, `schema_version` | UUID; schema semver |
| `subject_root_hash`, `base_root_hash` | State judged; mainline root it forked from |
| `change_list_hash`, `piece_id`/`fork_id`, `intent_id`, `task_node_id`, `mode` | Context; mode ∈ `race` \| `queue-prefix` \| `full-gate` |
| `outcome` | `PASS` \| `FAIL` \| `FLAKE` \| `ERROR` (judge infrastructure failure — never conflated with FAIL) |
| `gates` | Build; acceptance; regression (per-suite counts + failing test IDs); permission check (delta found vs declared); environment-diff (fixtures/tolerances/harness altered: bool) |
| `benchmarks` | Per row: fork value, mainline value, delta, tolerance, within_tolerance; `benchmark_set_version`; partition tag |
| `review` | Reviewer family + version, outcome, typed objection list; adjudication record if Rung ≥3 (§4), incl. order-symmetrisation result |
| `provenance` | in-toto Statement ref (§5): builder id/version, model ids, prompt-template hash, policy hash, task-graph hash, resolved input hashes |
| `usage` | Tokens per agent, wall ms, judge ms, forks attempted for the intent so far |
| `effects_declared` | Mocked effects recorded on the fork; real effects authorised for promotion |
| `judge` | Judge build/version, `judge_key_id`, host id, start/finish timestamps |
| `signature` | DSSE envelope over all fields above |

A promotion record is a separate signed object — {old_head, new_head, verdict_id, approver, timestamp} — appended to doc 09's hash-chained audit log.

## 8. Coordinator state machine

Host-side coordinator (doc 20 §3). Every transition is an audit-log event; illegal transitions are rejected by the state store.

**Intent:** `RECEIVED → PLANNING → DECOMPOSED → RUNNING → JUDGING → RESOLVING → AWAITING_APPROVAL → PROMOTED → ARCHIVED`. PLANNING requires typed acceptance criteria + envelope, else the intent is returned, never queued. `PLANNING..JUDGING → FAILED` on envelope exhaustion. `AWAITING_APPROVAL → REJECTED → ARCHIVED`. Post-merge regression: `PROMOTED → ATTRIBUTING → ARCHIVED` (§5). JUDGING is per fork/piece.

**Fork (race):** `CREATED → WORKING → FROZEN → SUBMITTED → JUDGED_PASS | JUDGED_FAIL`; `JUDGED_PASS → REVIEW → WINNER | LOSER`; `WORKING → CANCELLED` (early-exit, envelope stop, revocation); `WINNER → PROMOTED` on approval; `LOSER → ARCHIVED` (full artefacts for near-misses, summary + hashes otherwise).

**Piece (decomposition):** `QUEUED → PREFIX_TESTING → INTEGRATED` (onto queue-local root); `PREFIX_TESTING → EJECTED → RETURNED_TO_WORKER → QUEUED` (only with a new change-list hash); `EJECTED ×3 → RETURNED_TO_COORDINATOR`; all pieces INTEGRATED → `FULL_GATE → AWAITING_APPROVAL → PROMOTED` (single CAS); FULL_GATE failure bisects by prefix verdicts — offending piece EJECTED, the rest stay INTEGRATED.

**Invariants, judge-checked at every promotion** (doc 20 §7, plus one): (1) user-data objects are never a rollback/promotion target without explicit user action; (2) no fork-reachable state emits a real external effect; (3) head changes only via a promotion record citing a PASS verdict whose `subject_root_hash` equals the new head; (4) *no piece integrates on any base other than the current queue-local integrated root* — stale-base integration is the queue form of the stale-green bug, made unrepresentable rather than discouraged.

## 9. Anti-gaming, consolidated

Specification gaming emerges zero-shot in frontier language-model agents; direct reward optimisation *widens* the gap between observed and hidden reward; and gaming generalises — models trained on gameable curricula have generalised to rewriting their own reward function (https://arxiv.org/html/2606.15385v1 ; https://arxiv.org/html/2406.10162v2). Skalse et al.'s formal result — reward functions are mutually unhackable only in degenerate cases — means the goal is not an ungameable metric but a structure where gaming is *expensive, visible, and non-compounding*:

1. **Separation** — the measured cannot touch the measurement (§7; permission-check auto-fail).
2. **Hidden, rotating evaluation** — held-out partition, weekly rotation, gap monitoring (§2): the direct counter to memorisation-style gaming.
3. **Environment-diff gate** — altering fixtures, tolerances, thresholds, or harness behaviour is rejection regardless of results (doc 05), recorded as a named verdict field so attempts are countable.
4. **Seeded-defect exercises** — deliberately flawed changes submitted on schedule; the judge's catch rate is a published loop-health metric, and a falling rate freezes standing approvals.
5. **Append-only regression suite, non-author rule** (§2).
6. **Scoreboard sovereignty** — metric definitions change only by human decision, versioned; cross-version comparisons are invalidated in the ledger rather than passing silently.
7. **Provenance completeness** — a change whose producing configuration cannot be fully named (§5) cannot be promoted; gaming that hides its tracks fails on missing provenance before any behavioural question.

Residual risk: plausible-but-wrong changes passing every gate remain possible (doc 05). The answer is cheaper recovery — provenance bisection (§5) plus rehearsed rollback — and a human gate that graduates only where §3's evidence is earned.

## 10. Decisions summary

1. **Forks/judge:** judge is the bottleneck; Firecracker for unpromoted code, WASM for promoted components; 4 workers / 2 judge lanes / W=4, tuned to judge u≈0.6–0.75.
2. **Cadence/benchmarks:** every fork fast-gated, winners and queue steps full-gated; visible / held-out / fresh partitions; growth from failures, 35% judge-share cap.
3. **Standing approval:** per class, S0→S3 on pass counts and reversal rate <2%; capability/judge/builder classes never graduate; demotion automatic.
4. **Disagreement:** tests outrank models; one rebuttal; different-family adjudicator; unresolved → human, default reject.
5. **Attribution:** SLSA L3-equivalent signed in-toto provenance per promotion, prompt/policy by hash; bisect → replay → fix-through-loop.
6. **Merge queue:** Zuul prefix speculation + SubmitQueue conflict graph + GitHub ejection lessons + Sapling stable IDs; queue-local root, single CAS promotion, anti-loop guards.

*End of MP-03.*
