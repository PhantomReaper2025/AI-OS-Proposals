# 07 — Stability & Verification: Earning "Stabler," Not Claiming It

> **Status:** Proposal — verification, scope reduced by amendment to fit the roadmap.

Linux's stability record is real: well-run servers post uptimes in years, and NixOS already offers generation rollback most distros can't match. So this OS earns the word "stabler" only through architecture that shrinks what a failure can touch, a main timeline containing nothing but states that demonstrably booted and passed their gates, and published measurements against defined baselines. This proposal specifies the mechanisms — isolation with restart-from-proven-state, the proven-state line, targeted formal verification, continuous fuzzing and chaos testing, deterministic replay, self-health telemetry, and updates that cannot brick the machine by construction — plus the metrics that prove it or kill it.

## Proposal

### 1. Isolation and restartability: blast radius by construction

Every system service runs as an isolated component: own address space, own typed object handles, no shared mutable memory, communication only through typed capability channels. No ambient authority, no global state a crashing component can corrupt on its way down.

On top sits a supervision tree, borrowed from Erlang/OTP — the one mainstream technology with decades of "nine nines" field evidence:

- Every component has a supervisor holding its **last proven state**: the most recent checkpoint that passed its health contract (probes answered, invariants hold, error budget intact).
- A crash triggers restart **from that checkpoint** — not from scratch, not from corrupted pre-crash state. Target: p95 restart-to-healthy under 1 second.
- Restart intensity is capped (e.g. 3 in 60 seconds). A component that keeps crashing is quarantined; the system degrades per contract (reduced-function sibling, read-only mode, clean "unavailable"). Crash-looping forever is a system bug, not a service state.
- Drivers are components too. A driver crash must be a restart event, not a kernel panic — the largest structural difference from monolithic Linux, where an in-kernel driver fault takes the whole machine.


### 2. The proven-state line

A state earns a place on the main timeline only by passing, in order:

1. **Build gate** — reproducible build; two independent builds, identical hashes.
2. **Boot gate** — boots in a throwaway VM fork to a defined readiness point, in budget.
3. **Contract gate** — all component health contracts and system invariants pass.
4. **Workload gate** — the frozen benchmark task set completes without regression beyond tolerance.
5. **Soak gate** ("stable" promotion only) — 24h under synthetic workload plus chaos injection, zero invariant violations.

Failed states stay on side branches, inspectable forever — but never become the default boot state, the base for the next fork, or a rollback target. Here "current state" is always a *witnessed* state: the exact bits that boot have booted, under test, before being trusted — so rollback along the human's timeline is never a leap of faith.

Branch resolution is winner-takes-all (the project's proposed default): the judge scores competing forks, the winner joins the line after passing the gates, losers are archived. No automatic merging — merging is where unproven combinations are born.

### 3. Update safety: unbrickable by mechanism, not promise

An update is a candidate state, promoted through the same gates:

- Updates land on a **side slot** (the A/B model Android proved at scale). The running system is never modified in place; a power cut at any point leaves it bit-for-bit intact.
- First boot runs under a **boot watchdog** — boot-counter based, outside the OS being tested. If the new state doesn't reach readiness and pass its health contracts in budget, the machine automatically boots the previous proven state. No human, no recovery media.
- At least the last three proven states are **immutable and always retained**. Rollback is a boot-target switch in seconds.
- A state becomes default only after a probation window (proposal: 72h of normal use or equivalent soak) with error budgets intact; misbehaviour demotes it automatically, recorded on the timeline. All states are signed and verified by the boot chain before they can run.

"No update can brick the machine" is a claim about this mechanism — immutable fallback + external watchdog + atomic slot switch — and the mechanism is what gets tested, including by corrupting updates and cutting power mid-write.

### 4. Formal verification where it pays — and only there

Full OS verification is a known cost: seL4's proof took roughly 20 person-years for ~10,000 lines of C, maintained as the code changes. Verifying everything is a way to never ship. We verify the small pieces whose failure voids every other guarantee:

| Target | Why | Method | Honest cost |
|---|---|---|---|
| **Capability checker** — decides whether a handle may be used on an object; every isolation claim rests on it. Budget ≤3,000 LOC | Small enough to verify fully | Full functional verification against a short human-readable spec | 2–4 person-years initial, ~0.5/yr upkeep (budgeted as if agent assistance won't cut it) |
| **Fork/checkpoint engine** — if fork or restore silently corrupts state, the proven line and rollback are fiction | Invariants are the product | Model checking + proofs of core invariants (a checkpoint restores exactly what it captured; a fork cannot mutate its parent) | 1–2 person-years |
| **Boot/watchdog chain** — the unbrickable claim rests on it | Few states by design | Exhaustive state-machine verification | 3–6 person-months |
Everything else — drivers, services, tooling — is **not** formally verified: Rust's type system, contracts, fuzzing, and isolation carry the load, and docs may not imply otherwise.

### 5. Fuzzing and chaos as continuous citizens

Not a pre-release phase — permanent residents of the pipeline. Every typed component interface is fuzzed continuously (structure-aware fuzzers generated from the type definitions, plus a syzkaller-style fuzzer for the kernel/IPC surface); every new crash yields a minimised reproducer filed as a promotion-blocking defect. Random fork/checkpoint/restore/rollback sequences run millions of operations in simulation, asserting fork-engine invariants at each step. Scheduled chaos runs — kill random components, corrupt objects, drop messages, halt the VM at random points — are a promotion gate: pass means recovery within budget and zero invariant violations.

### 6. Deterministic replay

Every agent action and trust-boundary interaction is recorded in an append-only, content-addressed event log: inputs, messages, capability grants, scheduling decisions, and external inputs (where a network response can't be recorded, replay marks the divergence point honestly rather than faking determinism). A failure can then be replayed exactly, in a fork. Targets: ≥99% of core-service failures reproducible from logs; divergence is itself a defect, and core components are deterministic by default (no wall-clock, no unseeded randomness in the trusted core).

### 7. Self-health telemetry — about the system, never the user

The system continuously measures itself: restart counts and reasons, invariant violations, latency histograms, gate history, rollback events, error-budget burn, fork statistics. Stored locally in the content-addressed graph, it powers the supervisor's stability view — "network stack restarted 3 times this week, each recovered in <400ms, blast radius zero" — instead of trouble discovered from a frozen machine. Boundaries, plainly: no user content, no file contents, no application or conversation data; counters and timings about system components only, leaving the machine only as opt-in aggregates.

## Key decisions

1. **Isolation first, verification second.** Most stability comes from components that cannot hurt each other and restart cleanly; verification protects the small core isolation depends on.
2. **Restart from last proven checkpoint**; never crash-loop — quarantine and degrade per contract.
3. **The main timeline contains only gate-passed states**, resolved winner-takes-all. Failures live on branches: inspectable, never bootable by default; no automatic state merging.
4. **Updates are candidate states**: same gates, side slot, external watchdog, immutable fallbacks.
5. **Verify three small things fully** (capability checker, fork-engine invariants, watchdog chain); verify nothing else formally, and say so.
6. **Fuzzing, chaos, and replay are permanent infrastructure** with promotion-gate teeth; **telemetry is self-health only**, local by default — a project rule, not a buried toggle.

## Alternatives considered

- **Monolithic kernel in Rust.** Rejected: Rust removes memory-safety bugs — a large, genuine win — but any in-kernel fault can still panic the machine. Language safety without isolation leaves the blast radius at "everything."
- **Verify the whole kernel (seL4 route).** Rejected on cost and pace (~20 person-years for a far smaller kernel). We take its lesson — a small verifiable core — without its budget.
- **NixOS generations as the whole story.** Adopted in spirit, insufficient alone: NixOS rollback is typically *manual*, after a human notices breakage; generations are not health-gated (booting to a broken desktop still counts as booting). Watchdog rollback, health contracts as the definition of "booted," and runtime isolation/restart are exactly our deltas — without them we'd have no claim over NixOS at all.
- **"Linux is stable enough; add backups" / measure-only reliability.** Kept as the baseline, not the answer — and you cannot measure your way to a small blast radius.

## How we prove it's better (metrics)

Baselines: an LTS Linux distro and NixOS, same hardware, workload, and harness. Results published, win or lose. The project may say "stabler" publicly only about metrics where the current published measurement beats baseline, naming the metric; unmeasured dimensions are described as unproven.

| Metric | Definition | Target (v1) |
|---|---|---|
| Core-service MTBF | Time between failures needing more than an automatic restart, for the core set (kernel core, fork engine, capability service, supervisor) | ≥2× Linux baseline, identical workload; floor 4,000h in pre-release soak |
| Crash confinement | % of injected and field crashes limited in effect to that component | ≥99% in chaos suite; 100% for driver-class faults in the release gate |
| Recovery — component | Crash → healthy from proven checkpoint, p95 | < 1s |
| Recovery — bad update | First boot of failing state → back on previous proven state, unattended | < 60s, zero human actions |
| Update brick rate | Updates (incl. corrupted/power-cut tests) leaving the machine unable to boot a proven state without external media | 0 in a 1,000-cycle fault-injection suite; any field brick is a release-blocking postmortem |
| Updates rolled back | % of promoted states demoted in probation — reported, *not* targeted at zero (nonzero means the system works) | Reported; investigated if >5% in a quarter |
| Replay reproducibility | % of core-service failures reproducible from the event log | ≥99% |
| Fuzz yield trend | Unique crashes per 1,000 CPU-hours of interface fuzzing, per release | Strictly decreasing; an increase blocks "stable" promotion |
| Silent corruption | Checksum scrubs finding corruption no component flagged | 0 in gates; any field occurrence is top-severity |

## Risks

- **The verified core grows.** Each addition to the trusted base multiplies proof cost. Mitigation: hard LOC budgets; anything that doesn't fit is redesigned or stays unverified and isolated.
- **Restartability masks rot.** A service restarting in 400ms hourly looks reliable and is broken. Mitigation: restarts burn error budget; chronic restarters block promotion and surface as defects.
- **Gates get gamed — especially by agents.** A builder optimising for gate passage can produce states that pass tests and fail reality. Mitigation: soak and chaos gates, workload diversity, a judge outside the builder's control.
- **Narrow scope flatters metrics.** Beating Linux's MTBF on a fraction of its workload is meaningless. Mitigation: every published number carries its declared coverage.
- **Proof maintenance debt.** Underfunded proofs quietly stop matching the code. Mitigation: proofs are build artefacts — a state whose proofs don't check fails the build gate, same as code that doesn't compile.

## Open questions

1. **Soak vs speed:** is 24h soak + 72h probation right, or does the self-improvement loop need tiered lines (fast / stable) at different gate prices?
2. **Who owns health contracts?** A contract written by the agent that wrote the component is a weak witness. Do core contracts require independent authorship or human approval?
3. **Replay vs privacy:** recording external inputs makes replay faithful but may capture sensitive payloads. Hash-and-refetch, encrypt, or accept divergence — where is the line?
4. **Driver strategy:** real drivers are large and often Linux-binary-only. Does the Linux guest carry real hardware in v1, and which drivers justify native rewrites?
5. **What counts as "core"?** The MTBF target depends on the core-service list — a policy choice that can be gamed. Who fixes it, and how does it evolve?


---

## Amendment 2026-12-13 — external review fixes (see doc 13)

The verification table above budgets ≈3.5–6.5 person-years in total (capability checker 2–4, fork engine 1–2, watchdog chain 3–6 person-months). Proposal 12's roadmap is 9–15 months part-time. Both numbers were allowed to stand side by side; they cannot.

**Scope cut, effective until a later gate re-funds it:**

- **Boot/watchdog chain:** full state-machine verification stays — it is small, and the unbrickable claim rests on it.
- **Capability checker:** reduced to a machine-checked model of the specification plus property-based testing of the implementation. Full functional proof is deferred.
- **Fork/checkpoint engine:** reduced to proofs of the two core invariants (a checkpoint restores exactly what it captured; a fork cannot mutate its parent) over the core algorithm, not the full implementation.
- The claim discipline in this document applies to the reduced scope: the OS may claim "verified" only for what is actually verified at the time of the claim, at the level actually achieved.
