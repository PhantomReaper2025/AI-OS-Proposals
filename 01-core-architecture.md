# 01 — Core System Architecture

> **Status:** Proposal — load-bearing (architecture). Conflict #6 decided as hybrid in doc 20 §1, awaiting Phantom's ratification. Speed target superseded — see the cleanup amendment at the end.

This proposal defines the native world as five layers: a small Rust **framekernel**, a **forkable typed-object store** as the system's only state, **native services** built from capability-scoped components, an **agent runtime** that plans, forks, and proves work, and a **supervisor lens** through which the human watches, approves, and time-travels. Linux is neither foundation nor native interface: it runs in a hardware-isolated guest box, one application personality among others. The recommendation is to adopt the framekernel *architecture* proven by Asterinas/Ostd — single address space, all OS code in safe Rust above a small audited `unsafe` framework, monolithic speed with microkernel-style TCB discipline — while rejecting its Linux syscall ABI as our native ABI. Ours is typed object operations guarded by capabilities; the Linux ABI lives only inside the guest.

## Proposal

### Layer 0 — Framekernel (Rust, single address space)

The kernel follows the framekernel split: a privileged framework (working name **CoreFrame**, modelled on Asterinas's Ostd) is the only code permitted `unsafe` Rust, exposing safe abstractions for page tables, interrupts, DMA, scheduling, and user/kernel transitions. Everything above it — memory policy, network stack, storage, native drivers — is a kernel-resident service in safe Rust under `#![deny(unsafe_code)]`. Asterinas reports this split yields a memory-safety TCB of ~14% of the codebase, versus 44–66% for comparable Rust OS projects, because the language boundary, not the hardware boundary, does the separation. We adopt it as a hard rule: **TCB ≤15% of kernel lines**, CI-enforced, with zero `unsafe` outside CoreFrame as the target.

Because native services share the kernel address space, a service call is a function call — single-digit nanoseconds, no context switch, no message copy. That is the performance bet: monolithic call costs (Asterinas: 1.08 mean normalised LMbench vs Linux, 1.17× Nginx, 1.31× Redis, 0.85× SQLite) without Linux's ~30M-line C TCB. Fault isolation lost by sharing an address space is recovered at Layer 2: anything failure-prone or third-party never gets kernel residency.

Scheduling is work-aware, not fair-share-by-default, with three classes: **latency** (supervisor interaction, critical-path IPC), **agent** (fork-worker bursts, bulk-preemptible), and **background** (indexing, compaction). Fork workers freeze and resume as a group — a swarm awaiting a verdict costs no CPU.

### Layer 1 — The Object Store: the only state there is

There is no native filesystem. All persistent state — code, configuration, data, agent memory, system history — lives in one content-addressed, typed object store:

- Every object has a content hash, a schema type, a version, and a provenance record (which agent, branch, and capability created it).
- Objects form a Merkle DAG. A **system state** is a single root hash; forking = recording a new root that shares every unchanged object with its parent. Fork cost is O(changed metadata), not O(system size): target a full system fork in **<10 ms** with <1 MB of new metadata for an idle branch, via copy-on-write page tables for live memory and store-level CoW for persisted objects.
- Branch writes are private until merged. Resolution follows the locked default: **winner-takes-all** — the external judge scores candidate branches, the winner's root becomes mainline, losers stay addressable on the timeline forever, never silently deleted.
- Schemas are versioned and migrations are objects too, so an upgrade is itself forkable, judgeable, and reversible — what makes the OS "most upgradable" rather than merely updatable.

This layer is what makes the OS new: no mainstream Linux makes *the whole system — memory, state, history — one branchable graph* an agent can fork per task attempt.

### Layer 2 — Native services and components

Native functionality is delivered as **components**: versioned, schema-typed units with declared inputs, outputs, and required capabilities. Two residency tiers:

- **Kernel-resident services** (safe Rust, Layer 0 rules): object store, network stack, storage, native drivers, capability manager. Only first-party, reviewed code qualifies.
- **Sandboxed components**: everything else — parsers, tools, third-party code, unpromoted agent-written code. These run in WebAssembly (WASI-style) sandboxes or separate address spaces, reached by typed IPC. A crash restarts that component; it cannot corrupt store or kernel. Promotion to kernel residency is judged and scoreboard-gated, never a default.

Components communicate by **typed messages against published schemas**, never by scraping text. A tool returns a structured result or structured error — "errors that teach," enforced by the type system, not convention.

### Layer 3 — Agent runtime

The runtime is a system service, not an application. It owns: the **coordinator** (intent → task graph), **workers** (each on its own fork, with task-only capabilities), the **memory graph** (a semantic index over the store — retrieval is a query, not a filesystem crawl), and the **judge interface** (submits branch roots, applies winner-takes-all, records verdicts as objects). Capabilities are per-task, expiring, never ambient: no native root. Swarm limits — concurrency cap, per-task budgets, bulk freeze — are enforced via the scheduler classes: mechanism, not politeness.

### Layer 4 — Supervisor lens (human interface)

The human never administers the native system directly. The lens projects the object graph: intents, branches on a timeline, diffs as object changes ("these 14 objects, changed by these 2 agents, for this reason"), verdicts, resource use, and one-action rollback to any prior root. Approval is itself a recorded capability grant. A conventional desktop exists only inside the Linux guest.

### The Linux guest

Linux runs in a hardware-virtualised guest (KVM-class, or the framekernel's own hypervisor service) with a virtio device set, a read-mostly projection of selected store objects as a filesystem view, and no capabilities outside its box except through lens-approved bridges (one shared folder-object, one network policy). Legacy applications — browsers, office suites, Linux tooling, Docker images — run there unmodified. The guest is forkable by the same root-hash machinery, but it is a *tenant*: delete it and the OS loses an app personality, not its state, agents, or history. Guest target: ≥95% of bare-metal Linux CPU performance (typical virtualisation overhead 1–5%); explicitly not where we claim to beat Linux.

## Key decisions

1. **Framekernel architecture, native object ABI.** Adopt Asterinas/Ostd's architecture and discipline; not its Linux syscall interface.
2. **One store, no native filesystem.** All state is typed, content-addressed, versioned objects under a root hash. Files exist only as a view inside the guest.
3. **Winner-takes-all branch resolution** by an external judge outside the system agents can modify; losers archived, never merged automatically.
4. **Two residency tiers.** Kernel residency is earned, first-party, safe-Rust only; everything else is sandboxed. No third-party kernel code, ever.
5. **Capabilities, never ambient authority.** Per-task, expiring, recorded. No native root.
6. **Linux is a tenant.** The native world must boot, fork, and pass its scoreboard with the guest powered off.

## Alternatives considered

| Foundation | What it is | Strengths | Why not (as the base) |
|---|---|---|---|
| **Asterinas-style framekernel** (recommended) | Single-address-space Rust kernel; small `unsafe` framework (Ostd), all services in safe Rust; Linux-ABI compatible in the original | Linux-parity performance (LMbench 1.08, Redis 1.31×); TCB ~14% of codebase; >210 syscalls working; drivers and stacks exist today; safe-Rust services are what AI builders write and verify best | Its native ABI is Linux's — adopting it unchanged rebuilds an AI-maintained Linux, violating the locked design. We take the architecture and framework, not the interface. Forking it is real work (100K+ LoC), and its soundness rests on Ostd's safe-API encapsulation being correct |
| **Clean-slate Rust microkernel** (Redox-style) | ~40–50K LoC Rust kernel: scheduling, memory, IPC only; drivers, filesystems, network in userspace daemons | Smallest conceptual kernel; a driver crash restarts a daemon, not the OS; clean capability model; fully our design | Every service call pays IPC + context-switch costs on the hot path (hundreds–thousands of cycles vs a function call), fighting the "freaking fast" requirement where agents make millions of calls; driver ecosystem a decade behind (Redox, started 2015, still lacks modern hardware breadth); years to reach the framekernel's baseline |
| **seL4-style verified microkernel** | ~10K LoC C microkernel with machine-checked correctness proofs (~200K–480K lines of Isabelle, ~20 person-years), capability-based, IPC fastpath ~224–400 cycles | Strongest stability guarantee that exists: proved absence of whole bug classes, no correctness defect ever found in verified code; fast IPC for a microkernel (≈7× Fiasco.OC round-trip) | A kernel, not an OS — no drivers, filesystem, or network; the whole native world still gets built above it, unverified. Worse: **proof is per-version**. A self-rebuilding OS invalidates its proofs daily, and re-verification is measured in person-years, not CI minutes. It also verifies the C kernel, not the Rust services and store where most of our risk lives |

Building on the Linux kernel itself was rejected without prototyping: it makes Linux the foundation by definition, which the locked decisions exclude.

## How we prove it's better

Every claim is a scoreboard row, measured against current Ubuntu LTS and NixOS on identical hardware, published per release. The architecture is falsified if it loses rows it claims:

- **Fork cost:** full system fork (store root + live memory CoW) <10 ms, vs. the Linux composite (VM snapshot + overlay + git) measured in seconds. Target: **≥100× faster**.
- **Agent task time:** a fixed 20-task agent benchmark (code change, config change, data transform, recovery from induced failure): wall-clock and usage per judge-passed task. Target: **≥3× faster** *(superseded — see the cleanup amendment at the end of this document; the live criterion is pass rate + usage per pass, doc 20 §2)* than the same agents on the Linux guest, driven by function-call service access, store-query retrieval, and fork-per-attempt parallelism.
- **Rollback:** "reject this state" to running the prior root: target **<1 s for the repoint, <5 s to running** (tiers defined in doc 20 §1), vs. minutes for a distro restore.
- **Native call overhead:** store read/write and service-call latency vs. Linux syscall + filesystem equivalents (LMbench-style): target **parity or better**, replicating Asterinas's 1.08 LMbench methodology.
- **Footprint:** idle RAM/storage of the native system (guest off) vs. a minimal server distro: target **≤50%**.
- **Stability:** panics and store corruptions per 1,000 agent-task hours under fuzz/fault injection: target **zero store corruptions** (content addressing makes corruption detectable by construction), panic rate published, not asserted.
- **TCB:** `unsafe` lines outside CoreFrame = 0 (CI-enforced); TCB ≤15% of kernel, vs. Linux's effectively 100% trusted C.

## Risks

- **Forking Asterinas-class code and replacing its ABI is the biggest engineering risk.** The syscall layer is woven through the original; extracting the framework from the Linux personality may cost more than writing CoreFrame fresh. Mitigation: a time-boxed spike (Open questions) decides fork-vs-fresh on evidence.
- **Single-address-space services trade fault isolation for speed.** A safe-Rust bug is usually a panic, not corruption, but a panicking storage service is still an outage. Mitigation: restart semantics for kernel services, store journaling so services restart against a consistent root, and the sandbox tier for anything untrusted.
- **Winner-takes-all wastes work** when two forks each solve half a task. Accepted deliberately: losers stay inspectable on the timeline, and the coordinator can commission a synthesis task from both — a fresh fork, not a merge.
- **The object store is a single point of design failure.** Schema evolution, GC of unreachable roots, and DAG growth over years are unsolved at this scale in any production OS. Mitigation: GC and compaction are Layer 1 deliverables with scoreboard rows (store growth per 1,000 tasks).
- **The guest can become a crutch.** If real work migrates into the guest because native components are missing, the project quietly becomes the AI-maintained Linux it meant to replace. Mitigation: the agent benchmark runs guest-off; guest usage is reported per release.

## Open questions

1. **Fork or fresh CoreFrame?** A capped spike — extract an Ostd-style framework, boot a minimal native-ABI kernel, run the fork benchmark — decides whether we build on Asterinas code or only its architecture. Who runs it, and what's the time box?
2. **First native device set?** Storage + network + console, or also GPU (needed early if local inference is a first-class workload)?
3. **Where does the judge live physically?** "External" must mean a separate trust domain — separate machine, minimal host, or enclave? Assumed separate; deployment doesn't exist yet.
4. **WASM or address spaces for the sandbox tier — or both?** WASM is cheaper to fork; address spaces run unmodified binaries. This shapes the component SDK.
5. **How much of the timeline stays hot?** Every fork forever is ideal for the supervisor view, but storage is finite. What's the cold-storage policy for loser branches, and who — human or policy — decides?


---

## Amendment 2026-12-13 — external review fixes (see doc 13)

- **Asterinas readiness was overstated.** Its own book: no KVM support yet, so virtualisation on Asterinas runs under QEMU/TCG software emulation. The performance figures quoted in this proposal come from single-CPU benchmark configurations. Two consequences: (a) the Layer 3 guest target of "≥95% of bare-metal Linux CPU performance" is **suspended** — it is unreachable on an Asterinas-derived core until a KVM-class hypervisor exists, and any guest-performance claim must be re-measured on the actual core; (b) all Asterinas-derived speed expectations in this document are hypotheses to re-measure multi-core, not inherited results.
- **Isolation tiering is an open decision (README conflict #6).** This proposal's framekernel buys speed with *language-enforced* isolation inside one address space. Proposals 04, 07 and 10 buy containment with *hardware* isolation. Both benefit claims cannot be held at full strength at once. Until Phantom decides the tiering (which services, if any, earn kernel residency, and what crash-containment that forfeits), read this document's speed claims and 07's containment claims as alternatives under negotiation, not as a combined promise.

## Amendment 2026-12-13 — cleanup: the ≥3× agent-task target is superseded

The "Agent task time" target in this document (≥3× faster wall-clock than the same agents on the Linux guest) does not survive doc 13's Amdahl reconciliation: with 60–90% of task time spent waiting on the model (doc 11), kernel and interface speed can move total wall-clock by at most ~1.1–1.7×. The live metrics for agent-task performance are doc 12's amended criterion — pass rate and usage per pass, 1 vs 4 attempts, same model — as pre-registered in doc 20 §2. Read the ≥3× figure as a first-draft claim, not a target.
