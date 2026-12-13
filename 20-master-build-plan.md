# 20 — Master Build Plan (Grok, 2026-12-13)

> **Status:** Plan — Grok's master build plan. Its §1 decisions are working positions awaiting Phantom's ratification. Not a build approval.

*Filing note: produced by Grok at Phantom's request for the complete build plan — "every single detail, planning for building everything" — after his read of the full repo (README + docs 00–19, including all three external reviews and amendments). Filed verbatim below, formatting normalised. Friday's notes follow the plan. **Status: a plan, not an approval. No build is authorised by this document; Phase 0 still needs Phantom's go, and the Phase 1 host gate stands exactly where doc 12 put it.***

---

# Master Build Plan — AI-OS (Phantom's Vision)

Status: Design exploration → executable plan.
Authority: Doc 00 (North Star) wins every conflict. Amendments in 02/05/06/07/12/13 override original text. No money figures. Resource envelopes set by Phantom outside this document.

This is the complete end-to-end build plan. Every open conflict and open question is decided below. Where the original proposals cannot be built as written, the buildable version is stated plainly.

## 1. DECISIONS FIRST

### README Conflict List

**Conflict 1 — Fork latency targets differ by scope**
Decision: Four distinct, named operations with separate targets.

- Store-level fork (new head pointer only): <1 ms.
- Full system fork (store root + live memory CoW + service freeze): <10 ms (Phase 2+).
- Public scoreboard "fork-a-system": <100 ms to create the branch; <1 s to a usable agent inside it (endpoints corrected 2026-12-13 to doc 06's wording; Phase 1 baseline uses best Linux composition).
- Phase 1 spike acceptance: <10 s on stock Linux.

Reasoning: One name for four different operations produced false comparisons. Measurement in Phase 0 will freeze the exact definitions.
Falsifier: If the <10 ms full-system fork is never achieved on the chosen substrate after two genuine attempts in Phase 2, the claim is dropped and the scoreboard row is rewritten to the best achievable number.

**Rollback tiers (added 2026-12-13, consistency audit — resolving the doc 01 vs docs 02/06 split).** Rollback gets the same treatment as fork: *rollback-repoint* (the head pointer moves to a prior root; the rejection takes effect) — target **<1 s**, which is doc 01's figure scoped to the pointer operation; *rollback-to-running* (prior root booted, changed services restarted, state verified) — target **<5 s**, which is docs 02/06's figure. Doc 01's original row attached <1 s to the full to-running operation; that reading is corrected by this tiering.

**Conflict 2 — WASM components vs native speed**
Decision: Hybrid. WASM (or equivalent sandbox) is the default component tier. Trusted-core services (object store, capability manager, scheduler, network/storage critical path) may be promoted to native/kernel-resident only after they beat the WASM version by a pre-registered margin on the scoreboard and pass the isolation review.
Reasoning: Default isolation protects the system; promotion is earned by measurement, never by elegance.
Falsifier: If after promotion a service's crash rate or TCB growth exceeds the pre-registered limit, it is demoted.

**Conflict 3 — Rust-only vs Lattice**
Decision: Rust is the only language for native code until Phase 3 gate. Lattice (or any successor) is adopted component-by-component only if it beats Rust by the exact gate in doc 03 (+15 pts agent success, ≥30 % fewer repair loops, within 10 % performance) on a frozen scoreboard.
Reasoning: New language risk is deferred until the core is proven.
Falsifier: The gate numbers themselves are measured; if they are never hit, Lattice stays research.

**Conflict 4 — Ambition vs red-team cap**
Decision: The entire project is a capped research bet. Phase 1 must pass its three measured wins within 90 days of the host existing, or the project parks. Two exhausted envelopes without Phase 1 pass → default stop.
Reasoning: Doc 12 is correct. Open-ended rewrite is the most common death mode of previous "better OS" attempts.
Falsifier: None needed; the kill criteria are the control.

**Conflict 5 — Sequencing**
Decision: Phase 1 on stock Linux first (spike the loop). Native core is evaluated only after Phase 1 and Phase 2 gates pass and only if measurements show a wall the Linux-hosted loop cannot cross.
Reasoning: Measure-first rule applied to the largest decision.
Falsifier: If Phase 1 already produces the claimed agent-task and fork wins, the native-core evaluation still runs but starts with a higher bar.

**Conflict 6 — Two kernels (speed vs containment)**
Decision: Hybrid.

- CoreFrame (tiny audited unsafe framework) + a strictly limited set of first-party, safe-Rust services that are performance-critical and have been measured to need function-call speed may reside in the single address space.
- Everything else (drivers that are not virtio, third-party code, unpromoted agent code, parsers, tools) runs behind hardware or WASM isolation by default.
- Promotion from isolated to kernel-resident requires: (a) measured benefit on the scoreboard, (b) zero ambient authority, (c) restart-from-checkpoint semantics, (d) explicit Phantom approval.

Reasoning: Full framekernel speed claims and full hardware-isolation claims cannot both be held at maximum strength. The hybrid keeps the speed where it is proven necessary and containment everywhere else. Language isolation is not treated as a substitute for hardware isolation.
Falsifier: If after six months of production use the crash-containment rate of kernel-resident services is worse than the isolated tier by a pre-registered margin, all non-CoreFrame services are demoted.

### Open Questions from Docs 01–19 (condensed decisions)

**01 Core Architecture**

- Fork or fresh CoreFrame? → Time-boxed spike in Phase 3 evaluation month: extract Ostd-style framework vs write minimal CoreFrame. Decision by measured boot + fork numbers, not elegance.
- First native device set? → Storage + network + console only. GPU deferred (doc 19).
- Where does the judge live? → Separate trust domain: host process outside the agent VM / later a minimal host or enclave. Never inside agent-writable state.
- WASM or address spaces for sandbox? → Both supported; WASM default for new components, address spaces for unmodified binaries that need them.
- Timeline retention? → Losing branches 30 days default, mainline roots pinned permanently, user-configurable cold storage thereafter. Agents cannot pin.

**02 Forkable State**

- Chunk-store substrate v1? → btrfs (or ZFS if host prefers) for Phase 1–2. Native chunk store only if measurements show the filesystem substrate is the limiting factor.
- Running-process state? → Fork-at-rest for v1 (services restart from ServiceDef). CRIU-style live process checkpoint is Phase 2+ research, not required for gate.
- Schema evolution? → Readers must handle all historical versions; eager migration is a judged transaction, never silent.
- Multi-machine? → Single-machine first. Deferred.

**03 Lattice**

- Gate accepted as standing rule. No further decision needed until after Phase 3.

**04 Drivers**

- Virtio beachhead + IOMMU-isolated Linux guest passthrough for everything else. One hardware reference target only (AMD APU / unified memory per doc 19). No attempt at broad driver coverage.

**05 Self-building loop**

- Two resolution modes confirmed: race (winner-takes-all) for competing attempts at the same task; merge queue for complementary pieces. Merge-queue mechanics (dependency tracking, conflict detection, atomic promotion, recovery) specified in Phase 1.
- External effects: recorded/mocked on forks; real effects only on mainline after human approval.

**06 Scoreboard**

- Baselines = best available Linux mechanism, not distro defaults. Fork speed alone is not the moat.

**07 Verification**

- Reduced scope: watchdog chain fully; capability checker and fork engine reduced to model-checked invariants until a later gate. Three state domains become a formal invariant.

**08 / 16 Human Desktop & Supervisor**

- Real desktop is first-class. Supervisor/time-travel view is a workspace inside it, not the whole human interface. Takeover is a physical law (manual input never queued behind AI).

**09 Capabilities**

- No root, no ambient authority, task-scoped, time-boxed, attenuation-only. Prompt injection treated as OS-level threat that cannot mint privilege. Implemented from Phase 1 onward.

**10 Upgradability**

- Stateless typed-interface components. Live upgrade = pointer flip. WASM default, native for trusted core only after measurement.

**11 Scheduling**

- Waiting is normal. Model-waiting tasks park small. Fork is the unit of budgets. OS-level Model Service owns all provider calls.

**12 Roadmap**

- All kill criteria and Phase 1 amended criterion 3 accepted. Host is a separate, currently unauthorised gate.

**15 Learning**

- Four stores, observe → hypothesise → trial on fork → promote. Forgetting outranks rollback. Weights frozen. Learning never mints privilege.

**18 Native Application Framework**

- One app, two interfaces (GUI + AI semantic) generated from single state schema + typed action catalogue. Dual-edit conflicts are first-class objects; AI never wins by speed.

**19 Hardware & GPU**

- One frozen reference target (AMD APU / unified memory). GPU three jobs under strict arbitration: display frames preempt everything, inference yields at token boundaries, guest gets virtio-gpu only. Breadth is a non-goal.

All other open questions are either resolved by the above or deferred to the phase that first needs them, with a measurement gate.

## 2. PHASE 0 — SCOREBOARD FREEZE

Thesis: No code that claims "better" may be written until the scoreboard is frozen, the baselines are measured on real installs, and the exact pass/fail numbers (including the Phase 1 ratio) are written down.

### Exact final metric list (10 rows)

1. Boot to agent-ready (cold VM start → agent accepts task)
2. Idle RAM (native system, agent resident, guest off)
3. Fork-a-system latency (best Linux composition baseline → usable agent in branch)
4. Rollback latency (to last proven-good state)
5. Time-to-find (structural + semantic query over system state)
6. Agent task-completion (fixed task set, same model) — pass rate and usage per pass
7. Tool-call latency (structured local operation)
8. Build/test cycle time (one component, warm cache)
9. Scheduler latency under agent load (p99 interactive)
10. Learning curve (doc 15) — success rate, usage, autonomy on frozen 30-task set at day 1 / 30 / 90 (added after Phase 1)

### Benchmark harness

- Public, versioned repository of scripts.
- Reference hardware: one named machine (or cloud shape) that anyone can reproduce. Recorded in Phase 0.
- Baselines measured on minimal, sensibly tuned Ubuntu LTS Server, NixOS, and Arch (server profiles). Configurations published.
- Every comparison: same hardware, same day, scripted, ≥10 runs (30 for latency), median + p95 + p99 reported. Model time separated from system time.
- Changing a task or baseline creates a new scoreboard version; old results are never overwritten.

### 10 fixed Phase-1 tasks (inputs, steps, judge criteria)

1. Create a new user account with a specific home-directory layout and shell config. Judge: exact files and permissions present, account usable.
2. Install and configure a simple web server that serves a static page from a given directory. Judge: curl returns the expected content and status.
3. Apply a configuration change to an existing service and prove it is live without full reboot. Judge: service reports new config, old behaviour gone.
4. Recover from a deliberately broken configuration file (syntax error). Judge: service restored to last known-good, broken file archived.
5. Locate every occurrence of a specific string across system configs and produce a typed change-list. Judge: complete, no false positives, change-list is valid.
6. Parallel exploratory attempts of a packaging task; only the best result is promoted. Judge: winner passes functional tests, losers archived, no pollution of mainline.
7. Add a new scheduled job that runs a script and logs output. Judge: job appears in schedule, runs once successfully, log present.
8. Create a content-addressed snapshot of a working state, make a destructive change, then roll back. Judge: post-rollback state matches pre-change hash for system domain; user data untouched.
9. Multi-step data transformation pipeline (read → transform → write) with intermediate validation. Judge: final output matches golden, intermediates clean.
10. Agent is given a failing test suite and must produce a minimal fix that makes all tests pass. Judge: tests green, diff size and rationale recorded.

### 20-task set for doc 06

The 10 above plus 10 additional tasks covering larger code changes, multi-service interactions, semantic search under load, concurrent human+AI edits, and recovery from induced component crashes. Exact list frozen in Phase 0 and versioned.

### Pre-registered numbers

- Phase 1 fork: <10 s.
- Phase 1 rollback: <30 s.
- Phase 1 criterion 3 (amended): same model, 1 attempt vs 4 parallel attempts on the 10 tasks. Pass if 4-attempt pass rate is materially higher and usage-per-pass does not rise by more than the pre-registered ratio.
  Exact ratio (to be confirmed by measurement in Phase 0, but the form is fixed now): usage-per-pass of the 4-attempt run may be at most 1.4× the 1-attempt usage-per-pass while delivering ≥1.25× the pass rate. If the measured ratio that still feels "worth it" differs, it is written down before any Phase 1 run and never changed after a loss.
- All other targets remain labelled Plausible or Speculative until the harness reproduces them three times.

### Done criteria for Phase 0

- Scoreboard ≤10 rows frozen.
- All baselines measured and published.
- 10 Phase-1 tasks + 20-task set specified and golden outputs recorded.
- Phase 1 ratio written.
- Reference hardware named.

Kill criteria: Baselines cannot be measured, or scoreboard cannot be frozen to ≤10 metrics → project does not proceed.

## 3. PHASE 1 — THE SPIKE, FULL SPEC

Thesis: Prove the core thesis (cheap experimental forks + external judge + measurable agent improvement) on stock Linux before any native kernel work. This is the smallest real version of the system.

### Host setup

- x86-64 machine with hardware virtualisation, sufficient cores/RAM/NVMe for concurrent VMs (exact shape per doc 19 reference-target thinking: AMD APU class preferred for later unified-memory work).
- Hypervisor: KVM + QEMU. Nested virtualisation enabled if needed later.
- Host runs the judge and the coordinator control plane. Agents never run on the host.

### NixOS VM definition

- Declarative NixOS configuration that boots to a minimal agent-ready state.
- Entire system state lives on a CoW volume.
- Non-root account for the agent runtime.
- virtio devices only.

### CoW storage choice

Decision: btrfs (subvolumes + send/receive or snapshot).
Reasoning: Mature, available on every host, good tooling, sufficient for Phase 1 latency targets. ZFS is acceptable if the host already uses it and the operator prefers it; the abstraction must keep the substrate replaceable. Native chunk store is Phase 2+.

### Fork and rollback mechanism

- Fork = create a new btrfs subvolume snapshot (or ZFS dataset snapshot) of the working system state + record a new head pointer in a small host-side database.
- Agent works inside a disposable clone of that snapshot.
- Rollback = repoint the mainline head to a prior snapshot and restart services from the ServiceDef objects (or equivalent) of that state.
- Commands and data flow are scripted and versioned; every fork and rollback is logged as an immutable event on the host.

### Judge

- Runs exclusively on the host, outside any agent VM.
- Agents submit a branch root (snapshot ID + change-list) via a narrow, authenticated interface.
- Judge boots a throwaway clone, runs the fixed task tests + standing scoreboard checks, produces a structured verdict object (pass/fail, scores, usage, rationale).
- Verdict is written to an append-only, host-controlled store that agents cannot modify.
- Un-editable by construction: agents have no credentials or network path that can reach the judge's code or its result store.

### Swarm coordinator

- Host-side process.
- Concurrency cap (default 4 workers for Phase 1).
- Fork-per-worker lifecycle: create fork → grant task-scoped capabilities → worker runs → submit to judge → freeze or destroy.
- Two resolution modes (doc 05 amendment):
  - Race (winner-takes-all): competing attempts at the identical task. Highest-scoring valid branch becomes mainline; others archived.
  - Merge queue: complementary pieces of a decomposed task. Dependency graph tracked. Changes integrated one at a time, each re-tested after application. If an integrated change breaks a later one, the queue rolls back to the last known-good integrated state and the broken change is rejected or re-queued after repair. Atomic promotion of the whole queue only when the final state passes the full task suite.
- Recovery: every merge-queue step is itself a judged transaction; the timeline always contains a recoverable point.

### Three state domains enforced

- System state: forkable, rollbackable, winner-takes-all or merge-queue.
- User data: copy-on-write readable by forks; never rolled back or deleted by any fork or undo.
- External effects: mocked/recorded on forks; real side-effects only on mainline after explicit human approval.

### Exact done-criteria

1. Fork of working system state <10 s.
2. Rollback to any prior state <30 s.
3. On the 10 fixed tasks, same model: 4 parallel attempts raise pass rate materially and usage-per-pass stays within the pre-registered ratio (Phase 0).
4. One deliberately broken change rejected by the judge; one end-to-end rollback demonstrated.
5. Three state domains enforced and tested (user data survives rollback; external effects never fire on forks).

### Kill-criteria checklist

- Fork >10 s or rollback >30 s after two genuine attempts → kill the fork thesis.
- No material pass-rate gain, or usage-per-pass worse than the pre-registered ratio, after two genuine attempts → kill.
- Resource envelope for the phase exhausted with done-criteria unmet → phase stops.
- Two envelopes exhausted without Phase 1 pass → whole project review, default stop.

## 4. PHASE 2 — TYPED OBJECT LAYER, FULL SPEC

Thesis: Replace the filesystem-as-interface for system state with a content-addressed, typed object graph while keeping Linux as the kernel. This is the first native data model.

### Object model and schema language

- Every object: content hash (BLAKE3), type tag from closed registry, schema version, payload, parent hash, provenance, label.
- Large payloads: content-defined chunking (≤1 MiB rolling-hash).
- System root = manifest mapping role → object hash. Head = named pointer to root.
- Schema language: simple, versioned, declarative (Protobuf/Cap'n Proto style or equivalent). Readers must handle all historical versions.

### Content-addressed store

- Substrate: still btrfs/ZFS in early Phase 2; migration path to native chunk store left open.
- Immutability + path copying.
- GC: mark-and-sweep rooted at live heads + pinned mainline roots + retention window. Agents cannot pin. Target steady-state overhead ≤1.3× live mainline.
- Retention: losing branches 30 days default.

### Semantic index

- Derived, rebuildable. Structural fields synchronous; embeddings eventually consistent.
- Queries: type, provenance, dependency, semantic similarity. Targets: p95 structural <50 ms, semantic <200 ms on 10⁶ objects (numbers frozen after measurement).

### Typed ABI

- Components communicate only by typed messages against published schemas. No text scraping.

### Filesystem projection

- Read-mostly view of selected objects for tools that still need a POSIX tree. Never authoritative.

### Migration path from Phase 1

- Existing filesystem state is ingested as objects once. Dual-write period optional. After cut-over, system state lives only in the graph; filesystem is a projection.

### Done/kill criteria

- Time-to-find and agent context-loading improve ≥50 % vs Phase 1 filesystem baseline on the same 10 tasks, with no regression on fork/rollback.
- Kill: <50 % improvement or regression on fork/rollback → revert to filesystem projection and kill the native-object ambition for this cycle.

## 5. PHASE 3 — NATIVE CORE GATE

### Evaluation protocol

- One month of measurement only.
- Run the full scoreboard (rows that can be measured) on the Linux-hosted system vs a candidate native core.
- Go if the native core wins ≥3 scoreboard rows that matter for the agent workload and does not lose critical containment properties.
- No-go is a success outcome: Linux stays the core permanently; the project identity becomes the layers above it.

### If go

- Kernel scope: CoreFrame + the hybrid set decided in Conflict 6. TCB ≤15 % of kernel lines, CI-enforced, zero unsafe outside CoreFrame.
- Fork-Asterinas vs write-fresh: time-boxed spike measuring boot + fork numbers. Decision by numbers.
- Driver plan (docs 04 + 19): virtio only for native; all other devices via IOMMU-isolated Linux guest passthrough. One hardware reference target (AMD APU class). No breadth.
- Linux guest hosting: because Asterinas currently lacks KVM, the guest runs under TCG (software emulation) or the framekernel grows a minimal hypervisor service. Guest performance target is suspended until hardware virtualisation exists; the native system must still pass its scoreboard with the guest powered off.

## 6. PHASE 4 — DESKTOP, SUPERVISOR, APPS, LEARNING

### Build order

1. Human desktop + compositor (doc 16) that meets Fedora polish + Hyprland feel on the reference hardware.
2. Supervisor/time-travel view as a first-class workspace inside the desktop (doc 08 reframed).
3. Native application framework (doc 18): single state schema + typed action catalogue; GUI and AI semantic interfaces generated as two projections; dual-edit conflicts as objects.
4. G0→G2 guest-app on-ramp (compatibility → progressive native interfaces).
5. Learning system (doc 15): four stores, full promotion pipeline, forgetting that outranks rollback.

### Acceptance tests

- Desktop: input latency, app availability, and subjective "I can work here" compared with the three reference points in doc 00.
- Supervisor: every intent → fork → verdict → approve/undo path works end-to-end; takeover latency is instant.
- Native apps: parity between GUI and AI interfaces is compiler-checked; dual-edit conflicts never silently favour the AI.
- Learning: day-1 / day-30 / day-90 curves on the frozen 30-task set meet the pre-registered improvement targets; forgetting is complete and survives rollback; no privilege growth.
- Final gate: Phantom runs one real workload (e.g. XAU Lab pipeline or equivalent) for two consecutive weeks and voluntarily continues using the system without being asked.

## 7. SECURITY & VERIFICATION, THROUGHOUT

### Capability system (doc 09)

- Phase 1: task-scoped, time-boxed capabilities already enforced by the coordinator and judge. No ambient authority.
- Phase 2+: capabilities become first-class objects in the graph; attenuation is mechanical; vault-brokered secrets; prompt-injection surface treated as untrusted data that cannot mint privilege.
- Every phase: agents never hold credentials that can modify the judge, the capability manager, or the mainline head.

### Verification (doc 07 reduced scope)

- Watchdog chain: fully implemented and tested from Phase 1.
- Capability checker and fork engine: model-checked invariants only until a later gate.
- Three state domains formalised as invariants (doc 17):
  1. User-data objects are never the target of a rollback or of a fork write that becomes mainline without explicit user action.
  2. External-effect objects on a fork are always mocked or recorded; a real effect can be emitted only from a mainline state after human approval.
  3. System-state promotion always goes through the external judge; an un-judged root cannot become mainline.
- These three invariants are checked by the judge on every promotion and by continuous monitoring.

## 8. SEQUENCE & DEPENDENCIES

```
Phase 0 (Scoreboard) ──────────────────────────────┐
                                                    │
Phase 1 (Spike on Linux) ◄── host exists ───────────┤
                                                    │
Phase 2 (Typed Object Layer) ◄── Phase 1 pass ──────┤
                                                    │
Phase 3 Gate (Native Core eval) ◄── Phase 2 pass ───┤
         │ go / no-go                               │
         ▼                                          │
Phase 4 (Desktop + Learning + Apps) ◄───────────────┘
```

Critical path: Phase 0 → host decision → Phase 1 → Phase 2 → Phase 3 gate → Phase 4.
Parallel work possible inside each phase (harness vs tasks, coordinator vs judge, desktop shell vs learning stores, etc.).

Gate checklists (tickable): Every phase ends with a written checklist containing: measured numbers, done-criteria status, kill-criteria status, Phantom decisions required, and explicit pass / fail / kill outcome. On fail the phase may be re-attempted once under a new envelope; on kill the project parks or re-scopes.

What Phantom must provide at each gate: approval to open the next envelope, the host decision (Phase 1), any capability or policy exceptions, and the final voluntary-use verdict (Phase 4).

## 9. WHO DOES WHAT

- **Phantom:** all gate decisions, host provision, reference hardware choice, capability policy, the two-week voluntary trial, closest supervision of novel systems code and security invariants.
- **AI agents:** bulk of implementation, test writing, documentation, exploration on forks, scoreboard runs, learning-store population.
- **Future human contributor:** driver work, compositor polish, formal verification expansion, anything requiring long-context hardware debugging or deep kernel experience.

Current models are weakest at novel systems code, undocumented hardware quirks, and silent corruption bugs (doc 12 red-team point 4). Those areas receive the highest human supervision density; agents are restricted to well-specified, testable slices with the external judge as the final gate.

## 10. RISKS PER PHASE + PROJECT DEATH MODES

### Phase 0

- Cannot measure baselines → kill. Early warning: first measurement script fails. Response: stop.
- Scoreboard creeps above 10 metrics → rewrite and freeze.

### Phase 1

- Fork/rollback too slow on chosen CoW → try alternate substrate once, then kill thesis.
- Pass-rate gain fails the ratio → kill.
- Judge becomes editable or external effects leak → immediate stop and redesign.

### Phase 2

- Object layer slower than filesystem on find/context → kill native-object ambition.
- Write amplification explodes → fall back to coarser Blob versioning.

### Phase 3

- Native core wins <3 rows → no-go (success).
- Asterinas/KVM gap makes guest unusable → stay on Linux core or grow minimal hypervisor.

### Phase 4

- Desktop fails voluntary-use trial → kill or radical re-scope.
- Learning curve flat or negative → learning proposal failed; publish and disable proactive learning.

### Five most likely ways the whole project dies (ordered)

1. Linux ecosystem gravity: real work migrates permanently into the guest; native layers become a lobby. Detected by Phase 4 voluntary-use test.
2. Solo bandwidth exhaustion: supervision time for priority work is consumed for two consecutive months with no gate passed → automatic park.
3. Novel systems code exceeds model capability and human supervision capacity → residual corruption or instability that the judge cannot catch.
4. Scoreboard discipline slips once (metric redefined after a loss) → all claims become untrustworthy.
5. Host or envelope never authorised → Phase 1 never starts; project remains design only.

This plan is the buildable version of everything in the repository under the authority of Doc 00 and the amendments. Every claim is tied to a measurement gate. The project survives only as a capped, falsifiable research bet that produces usable artefacts even if the full OS never ships.

---

## Friday's notes (2026-12-13)

1. **The decisions in §1 are the plan's working positions, not Phantom's ratifications.** In particular, conflict #6's hybrid was proposed by ChatGPT (doc 17) and adopted by Grok as the plan's foundation. It is now the position to beat — but it becomes *decided* only when Phantom says so.
2. **Scoreboard row 10 (learning curve) is marked "added after Phase 1."** A frozen scoreboard should not grow rows mid-flight. Fix when Phase 0 runs: freeze row 10's *definition* in Phase 0 (the frozen 30-task set and the day 1/30/90 protocol from doc 15), even though it is first *measured* in Phase 4.
3. **The 1.4× usage-per-pass ratio is the plan's tightest number.** Four parallel attempts staying within 1.4× usage per pass only works if doc 05's early-exit rule (cancel remaining forks once one passes with margin) does heavy lifting. It is pre-registered and falsifiable, which is what matters — but Phase 0 should sanity-check it against a dry run before it hardens.
4. **Desktop build order.** The desktop is designed already (doc 16) but built last (Phase 4), per doc 12's sequencing. "Designed together from the beginning" (docs 00/17) is satisfied at the design level; the build order stays loop-first. Recorded so nobody later claims the plan contradicts the vision — it doesn't, but the distinction should stay explicit.
