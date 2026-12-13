# 10 — Upgradability & Component Architecture

> **Status:** Proposal — load-bearing (components & upgrades).

**Summary.** Every part of this OS above the kernel — and, by a special path, the kernel itself — is an independently versioned component with a typed interface, no private persistent state, and a content-addressed identity, so upgrading any part is a small, reversible pointer swap, not a system-wide event. Replacements are rehearsed on a fork before anything live changes, and the swap works because state lives in the object graph, not the component — making live upgrade, instant downgrade, and old/new coexistence normal. Targets: **0% of non-kernel upgrades require a reboot, median live cutover under 5 seconds, any downgrade under 1 second** — numbers no mainstream Linux can post.

## Proposal

### The component contract

A component is a signed, content-addressed bundle containing: (1) code — a WASM module or native Rust binary, per the tiering below; (2) a manifest declaring the typed (WIT-style) interfaces it *provides* and *requires*, each versioned; (3) the capability set it requests (objects, network endpoints, devices — nothing ambient); (4) its state schema — which object types in the graph it owns, plus migrations between schema versions; and (5) its tests and benchmark expectations. A component holds **no state that matters in its own memory or private files**: everything it must remember lives in the object graph, written through its typed interface (caches only if marked disposable and rebuildable). This one rule — *code is replaceable; state is not in the code* — makes everything else here cheap.

### Three tiers: WASM by default, native Rust by exception

- **Tier 2 — WASM components (default, ~80% of the system).** Parsers, protocol handlers, indexers, converters, policy engines, all third-party code. WASM gives a real sandbox (no syscalls except through granted capabilities), near-native speed for most workloads, and millisecond startup — which matters when upgrades constantly spawn shadow instances.
- **Tier 1 — Native Rust services (trusted core).** The object-store hot path, network data plane, graphics composition: native Rust binaries in separate processes, speaking the *same* typed interfaces over IPC. They pay IPC overhead to buy isolation — a Tier 1 crash is a component restart, not a system crash.
- **Tier 0 — The kernel.** Deliberately minimal (below).

### Live upgrade: the five-step handover

1. **Spawn shadow.** The new version starts alongside the old, attached to a *fork* of its state, warms its caches, declares readiness.
2. **Replay check.** Recent real requests are replayed against both versions and the typed outputs diffed. Divergence beyond the declared tolerance fails the upgrade before anyone sees it.
3. **Epoch cutover.** The registry — a single versioned object in the graph — flips its pointer for that interface at an epoch boundary. In-flight calls finish on the old version; new calls go to the new one.
4. **Drain and retain.** The old version finishes in-flight work, is quiesced, and stays installed for a retention window (default: 10 generations or 7 days, whichever is longer).
5. **Commit or revert.** The upgrade becomes a node on the system timeline. If post-cutover health checks (error rate, latency, judge spot-tests) fail inside the window, the pointer flips back — that flip *is* the downgrade, under a second, because both versions shared the same graph objects all along.

Schema changes ride the same mechanism, expand-migrate-contract style: migrations are declared in both directions, run on the fork first, and during coexistence the graph serves both schema views until no installed component requires the old one. No down-migration, no live upgrade — such a change needs a fork-merge with explicit supervisor approval, stated up front, not discovered mid-rollback.

### Interface versioning and coexistence

- Interfaces are versioned independently of components: `storage.objects@2.1`, not "the storage release."
- **Compatibility rule:** within a major version, changes must be additive (new operations, new optional fields). Removing or narrowing anything is a new major version — enforced *mechanically* by IDL diffing at registration: the registry refuses a breaking change labelled "minor."
- The registry supports **N and N−1 of every interface simultaneously**, as a floor. During a fork test the candidate fork may run v3 providers while mainline runs v2 — both are ordinary registry states, so testing an upgrade *is* running the upgrade, just on a fork.
- For unavoidable breaking changes, the system *generates* an adapter component from the two IDL versions where the mapping is mechanical (renames, field moves, unit conversions), and flags it for review where it isn't. Deprecation is counted in system generations; the supervisor view lists every in-use old version and its pinning components — nothing is silently dropped.

### Upgrades flow through the self-building loop

Upgrades are the loop's most common case, not a separate maintenance activity. An agent, the supervisor, or a scheduled freshness check proposes one as a branch: the new version is installed on a fork, and the judge runs its tests, the contract tests of every interface it touches, replay checks, and scoreboard benchmarks. The supervisor reviews a legible diff: interface changes classified breaking/additive; capability changes — any *new* capability request needs explicit approval, because a component may never gain power as a side effect of a version bump; benchmark deltas; test results. Approval runs the handover on mainline; rejection costs nothing but the fork.

### Downgrade as a first-class operation

Downgrade is upgrade with the version numbers reversed, exposed as one timeline action: *return this component to generation N*. Same handover, same replay check, same sub-second flip — plus **automatic downgrade**: breach a declared health budget after cutover and the supervisor reverts unasked, filing the incident, with both versions' logs, on the timeline.

### Third-party components

Third parties ship **Tier 2 WASM only**, under the full contract. Install verifies the signature and checks the code's actual imports against its declared surface. Inside the sandbox, undeclared access is not merely denied but *impossible* — the handles do not exist in its environment. Grants are per-install, shown in plain language, revocable live at the next epoch. A misbehaving third-party component can be downgraded, tightened, or removed with the same pointer operations as a core one; its state stays in the graph, owned by the user's system, never trapped in the vendor's binary.

### Upgrading the kernel

The kernel cannot hand over to a shadow copy of itself in place, so the design attacks on three fronts. **Shrink it:** the kernel keeps only scheduling, memory, capability enforcement, IPC, and object-graph primitives; drivers and filesystems live in Tier 1, so kernel releases are rare and small. **Rehearse it:** a candidate kernel goes into the inactive A/B slot and first boots *as the kernel of a full system fork in a VM on the live system*, running the entire judge suite — only a kernel that has already run this exact system is approvable. **Make the remaining reboot cheap:** service state persists in the graph across it and components resume rather than restart cold, targeting under 5 seconds of interruption with agent tasks and sessions intact. A boot watchdog enforces the exit: miss the supervisor heartbeat budget and the bootloader returns to the previous slot automatically. Kernel downgrade is a boot fact, not a rescue-USB event.

## Key decisions

1. **State lives in the object graph, never in the component** — it converts upgrades from surgery into routing.
2. **Hybrid tiers, one interface:** WASM by default, native Rust for the trusted core; components move tiers without rewrites.
3. **The registry pointer flip is the upgrade** — and the downgrade, and the auto-revert. One atomic operation.
4. **Interfaces versioned separately from components; additive-only within a major version, mechanically enforced; N and N−1 always coexist.**
5. **Mandatory down-migrations** for live-upgradable components; the rest are labelled and gated behind fork-merge approval.
6. **No silent capability growth:** new capabilities are a permission decision, surfaced as one.
7. **Kernel upgrades by rehearsal and A/B slots, not faith** — and a kernel kept too small to need them often.

## Alternatives considered

- **NixOS generations — steal the atomicity, reject the granularity.** NixOS proves atomic, roll-backable system states work. But its unit of change is the whole generation: one library update rebuilds the world, and rollback reverts *everything*, including changes you wanted to keep. We steal the generation/timeline model and content-addressed store, and push granularity down to component and interface.
- **Android APEX / Mainline — steal staged rollout and the rollback manager, reject reboot-centrism and gatekeeping.** APEX proves modular updates can ship through a store-like pipeline at planetary scale, with automatic rollback on boot failure; our watchdog and A/B slots borrow directly. But APEX updates still need a reboot, cover only vendor-blessed modules, and serve the vendor's fleet, not the machine's owner.
- **Microservice versioning — steal the techniques, reject the setting.** Contract tests, blue-green deploys, expand-migrate-contract, schema registries: all stolen — the handover *is* blue-green plus a replay check. Rejected is the setting: independently operated services with no global atomic state, where one upgrade is a week of coordination. One machine, one graph, one registry gives microservice discipline with monolith-grade atomicity.
- **Browser extensions — steal the manifest, reject the versioning free-for-all.** Extensions prove capability manifests and sandboxed third-party code work at consumer scale — but their ecosystems are notorious for breaking changes and permission creep, precisely what our IDL diffing, mandatory coexistence, and no-silent-capability-growth rules prevent.
- **Pure WASM, or pure native Rust with dynamic loading — both rejected.** WASM-only pays real performance costs on the hot paths and fits some hardware patterns poorly; native in-process plugins make one component's memory bug everyone's crash and give third parties no trustworthy sandbox.

## How we prove it's better

Against Ubuntu LTS and NixOS, identical hardware, published per release:

| Metric | Target |
| --- | --- |
| Non-kernel upgrades requiring reboot | **0%** |
| Component upgrade cutover (shadow warm → flip → healthy), p50 / p95 | < 5 s / < 30 s |
| Downgrade to any retained generation | < 1 s flip, < 5 s to healthy |
| Kernel upgrade interruption, all sessions/tasks resumed | < 5 s |
| Upgrades rehearsed on a fork with full judge suite before mainline | 100%, kernel included |
| Interfaces with N and N−1 live simultaneously | 100%, verified continuously |
| Silent capability gains via upgrade | 0, audited |

Backed by two recurring drills: a **monthly live upgrade** of the ten most-changed upstream components during active agent work (log published), and a **chaos downgrade drill** — a deliberately broken version, approved, detected, and auto-reverted on the clock.

## Risks

- **The state rule is a discipline, and disciplines erode.** One component caching "just this one thing" privately silently breaks its own live upgrade. Mitigation: Tier 2's sandbox makes private persistent storage unavailable by default — breaking the rule needs a reviewable exception.
- **IDL rigidity vs. real change.** Additive-only can ossify interfaces into cruft; major versions are the release valve, but the tension is permanent.
- **Replay checks can lie.** Recorded traffic may miss the path the new version breaks. Replay is one gate among several — contract tests, fork soak, health budgets, auto-revert — and every incident must record which gate *should* have caught it, feeding new tests.
- **WASM performance surprises** in a component that outgrows Tier 2. Tier promotion is a designed path, and per-component latency is on the scoreboard, so surprises arrive as data. Likewise, VM kernel rehearsal can miss bare-metal-only faults — the boot watchdog and automatic slot fallback stay mandatory even after a clean rehearsal.

## Open questions

1. **Retention economics:** retained code is cheap; retained *schema views* are not. Budget: 10 generations, 90 days, or storage-pressure-driven — and who decides?
2. **Contract-test ownership:** provider, consumers, or the judge suite's maintainers? Microservice history says governance matters more than tooling here.
3. **Adapter trust limits:** which breaking changes can be adapted mechanically with confidence, and are generated adapters allowed in Tier 1 or confined to Tier 2 until proven?
4. **Third-party trust roots:** reviewed store, web of trust, or pure supervisor-decides? The sandbox limits blast radius, but a popular component's *update channel* remains a supply-chain target.
5. **Review fatigue:** if upgrades are nearly free, agents propose them constantly. What batching or risk-tiered auto-approval keeps "most upgradable" from becoming "most nagging"?
