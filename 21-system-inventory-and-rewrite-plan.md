# 21 — Full System Inventory, Structure & Rewrite Plan (Grok, 2026-12-13)

> **Status:** Plan — companion inventory to doc 20. Same status.

*Filing note: produced by Grok as the companion to doc 20 — the complete inventory and rewrite doctrine that sits on top of the master build plan's sequencing skeleton. Filed verbatim below, formatting normalised. Friday's notes follow the document. Status unchanged: design/research only, no build approved.*

---

# Full System Inventory, Structure & Rewrite Plan

(Aligned to the entire AI-OS-Proposals repository, Doc 00 as north star, all amendments applied)

This document reviews the previous master build plan against the complete repo and then delivers the complete, concrete structure of the system: every major component, every driver class, every application tier, what must be rewritten as a native app or driver/service, and the exact order and rules under which that happens.

## Review of the Previous Build Plan

The previous plan is consistent with the repo on the critical axes:

- Doc 00 (two first-class users, real desktop + native AI, self-learning as memory, measurable claims) is correctly treated as supreme.
- Amendments to state domains (02), resolution modes (05), scoreboard baselines (06), reduced verification (07), Phase-1 criterion (12), and the external-review fixes (13) are respected.
- Conflict #6 was resolved as hybrid (tiny CoreFrame + measured promotion to kernel residency, isolation by default) — this matches the tension between 01 and 04/07/10 and is the only coherent position.
- Phase sequencing (Linux spike first, typed object layer, then native-core gate) is correct and follows the measure-first rule.
- No money figures, no resurrected 2×/3× wall-clock claims, no supervisor-only human.

Minor refinements required by the newly examined documents:

- Driver isolation must be absolute (IOMMU + de-privileged components) regardless of framekernel vs microkernel choice (doc 04).
- The desktop is not "Phase 4 polish"; its shared-state + takeover invariants must be designed from the first compositor sketch (doc 16).
- Native apps are defined by a single schema + action catalogue with two generated projections (doc 18); this is load-bearing and must be present in the SDK from the moment the first native app is written.
- Hardware is one frozen reference target (AMD APU class, unified memory) with strict GPU arbitration (G0 display always wins) (doc 19).
- Component model (doc 10) is the universal packaging and upgrade mechanism for everything above the kernel (and a special path for the kernel itself).

The previous plan remains the skeleton. Everything below is the fleshed-out inventory and rewrite doctrine that sits on top of it.

## Complete System Structure

The system is organised as five layers (doc 01) plus the Linux guest:

**Layer 0 — CoreFrame (tiny audited unsafe framework)**
Only page tables, interrupts, DMA, scheduling primitives, capability enforcement primitives, and the object-graph primitives. TCB target ≤15 % of kernel lines. Everything else is a component.

**Layer 1 — Object Store & Registry**
The single content-addressed typed object graph (doc 02, amended). Heads, change-lists, three state domains (system / user-data / external-effects), GC, semantic index. The registry of all components and interfaces lives here.

**Layer 2 — Native Services & Drivers (capability-scoped components)**
All system functionality above CoreFrame. Default tier = WASM (or equivalent sandbox). Trusted-core services may be promoted to native Rust processes or (rarely) kernel residency only after measured benefit + isolation review.

**Layer 3 — Agent Runtime**
Coordinator, workers, Model Service, learning service, judge interface. All task-scoped capabilities. Never ambient authority.

**Layer 4 — Human Desktop + Supervisor Workspace**
One compositor, one shared state, two projections (spatial human + semantic AI). Oversight/timeline is a workspace inside the desktop, not a separate mode (doc 16 + amended 08).

**Linux Guest**
Hardware-isolated (IOMMU/VFIO). Carries the entire legacy application ecosystem on day one. Windows are first-class citizens of the native compositor. State is projected read-mostly where useful; never authoritative for system state.

## Driver Plan (strictly per docs 04 + 19)

Drivers never run with full kernel privilege. Isolation (IOMMU-restricted DMA + de-privileged component) is non-negotiable.

**Beachhead (Phase 1–2, VM-first life)**

- virtio-blk, virtio-net, virtio-gpu, virtio-console, virtio-input, virtio-rng, virtio-fs, virtio-snd.
- One Rust (or WASM) driver per class. These are the hardware for the entire early life of the system.

**First bare-metal native drivers (only after Phase 3 go and only on the single reference target)**
Order is fixed by standardisation, not ambition:

1. NVMe
2. xHCI (USB) + mainstream Ethernet
3. Everything else stays in the guest forever or until a later gate.

**GPU**

- Native: only the minimal path required for the compositor (G0) on the reference AMD APU.
- Arbitration is absolute: G0 (display) holds a constructed guarantee — static queues plus inference chunked at ≤2 ms, per MP-07; there is no true hardware-reserved slice — and can preempt G1 (local inference) at frame/token boundaries. G2 (guest / bulk) gets the remainder.
- Memory-bandwidth budgeting is part of the arbiter (unified memory).
- Serious GPU compute and any discrete-GPU work stays in the guest via passthrough (or virtio-gpu). Native full GPU stack is deferred indefinitely.

**Everything else (Wi-Fi, exotic NICs, capture cards, vendor accelerators, most audio, etc.)**
VFIO/IOMMU passthrough to the Linux guest. The guest driver runs; a thin typed interface exports the service back to the native world. A crashing guest driver cannot touch native memory or the object store.

No big-bang native driver tree. No rewriting Linux drivers "for purity."

## Native Services Inventory (what must exist)

These are the permanent native services. All are components under the doc 10 contract (typed interfaces, no private persistent state, content-addressed, live-upgradeable).

**Core (must be present from Phase 1 or early Phase 2)**

- Object Store (Layer 1)
- Capability Manager / Vault
- Component Registry
- Scheduler (work-aware, three classes: latency / agent / background)
- Model Service (owns all provider calls, rate limits, usage accounting)
- Judge Interface (host-side, un-editable by agents)
- Fork / Timeline Manager
- Semantic Indexer

**Desktop & Input (Phase 4, but designed from the first sketch)**

- Compositor (Rust, Wayland-class protocol, tiling + floating, keyboard-complete, one-frame switches, animations interruptible by input)
- Input path (reserved priority, enforces takeover law: zero queued human events)
- Window / Workspace Manager (shared state with AI)
- Notification / Activity Card system (ambient, located, quiet)

**Learning (doc 15)**

- Learning Service (background, observe → hypothesise → trial on fork → promote)
- Four stores as ordinary typed objects: MemoryFact, Workflow, Skill, PerfFact

**System utilities that become services**

- Settings (native)
- File Manager (native, dual-interface)
- Package / Component Manager
- Backup / Snapshot UI (surface over the timeline)
- Network Manager (native control plane; data plane may stay virtio longer)
- Power / Thermal Manager (feeds PerfFact store)

Any service that today would be a traditional daemon is either one of the above or a Tier-2 WASM component.

## Application Tiers & What Must Be Rewritten as Native Apps

**Tier G0 — Plain guest app (permanent for the long tail)**
Any Linux application. Runs in the guest, window managed by the native compositor, visibly framed as guest. AI can only operate it through whatever automation the guest itself offers. No rewrite required. Day-one requirement: top-50 desktop apps work at full guest quality.

**Tier G1 — Wrapped guest app**
A thin native wrapper component (doc 10) that publishes a partial semantic interface by observing the guest app's real surfaces (files, D-Bus, database, scripting interface). Coverage and confidence are declared per action. Parity score is public. This is the on-ramp, not a second-class citizen.

**Tier G2 — Native app (the real target)**
One program, one state schema in the object graph, one action catalogue.

- GUI projection and semantic projection are both generated from the same declarations.
- Parity is a compile-time / registration property, not a hope.
- Actions declare reversibility class, blast radius, and required capabilities.
- State domain map (user-data / system / external-effect) is part of the schema and enforced by the store.
- Dual-edit conflicts become first-class conflict objects; the AI never wins by speed.
- Human in-flight work on an object is pinned against AI writes.

**Priority order for native (G2) apps — exposure and dual-interface value, not size**

Must be native early (high dual-interface payoff + central to daily use):

1. Files / File Manager
2. Settings
3. Text Editor / Code Editor (the human's 1 a.m. tool and the AI's primary workplace)
4. Terminal (if kept; or a native command runner)
5. Mail
6. Calendar / Tasks
7. Browser is not required to be native early; G0/G1 is acceptable for a long time because the web is the web.
8. Media player, image viewer, PDF viewer — G1 wrappers first; native only if the dual-interface win is clear.
9. Anything that is only ever used by hands stays G0 forever. Pretending otherwise wastes the scarcest resource (time).

**Rewrite rule (doc 04 + 10 + 18, strengthened):**
A component or app is rewritten only when the rewrite (a) passes the original's tests, (b) beats it on a named scoreboard row or dual-interface metric, and (c) is fully reversible via the timeline. Nothing is rewritten for purity, language nationalism, or "it would be nicer."

Parsers and format handlers that consume untrusted bytes are the highest-priority rewrites (security exposure). Network-facing and privileged services next. Drivers only in the order above. Applications only when the dual-interface property is the actual product.

## Component & Upgrade Structure (doc 10 applied everywhere)

- Every service and every native app is a signed, content-addressed component.
- WASM by default (~80 %). Native Rust processes for the trusted core. Kernel residency only by measured promotion under the hybrid rule.
- Live upgrade = shadow spawn on a fork → replay check → epoch pointer flip in the registry. Downgrade is the same flip in reverse (<1 s).
- Interfaces version independently; additive-only within a major version, mechanically enforced. N and N−1 always coexist.
- Schema migrations are declared and bidirectional for live-upgradable components; rehearsed on a fork.
- No private persistent state inside a component. Everything lives in the object graph.
- Kernel upgrades use A/B slots + full-system-fork rehearsal in a VM + boot watchdog.

This is the only packaging and upgrade mechanism. There is no "apt", no "systemctl enable", no special snowflake path for core services.

## What Explicitly Does Not Get Rewritten

- Firmware, microcode, GPU shader compilers, vendor blobs — never.
- The Linux guest's internal drivers and libraries — never.
- Long-tail applications that have no dual-interface value — stay G0.
- Anything whose only justification is "it should be in Rust" — rejected by the measured-replacement rule.
- Broad hardware support — permanently refused in favour of one reference target.

## Build Order Implications (refines the previous plan)

Phase 1 (Linux spike) already exercises fork, judge, three state domains, and basic capability scoping.
Phase 2 introduces the object graph and the first native services (store, registry, capability manager).
Phase 3 gate decides whether CoreFrame + hybrid services are justified by numbers.
Phase 4 builds the compositor and the first native apps (Files, Settings, Editor) against the dual-interface SDK, then the learning stores, then the rest of the desktop surface. Guest apps are present from day one of the desktop.

The dual-interface SDK and the three state-domain invariants must be designed before the first native app is written; they are not polish.

This is the complete, concrete structure demanded by the entire repository. Every major piece is named, its tier is decided, its rewrite (or non-rewrite) rule is stated, and the driver and application strategies are the ones the documents themselves require. The previous build plan remains the sequencing and gating skeleton; this document is the inventory and doctrine that fills it.

If you want the next level of detail on any single item (exact WIT-style interfaces for the first five native services, the precise compositor scene graph, the first G2 app's schema + action catalogue, or the NVMe driver acceptance tests), name it and it will be expanded to the same standard.

---

## Friday's notes (2026-12-13)

1. **The "~80 % WASM" figure is Grok's estimate, not doc 10's.** Doc 10 sets the default (WASM) and the exception path (native for the trusted core); it does not fix a proportion. Treat the number as a planning guess, not a spec — in this repo, invented numbers get marked, so it is marked here.
2. **This document refines doc 20's build order in one place that matters:** the desktop's shared-state and takeover invariants, and doc 18's dual-interface SDK, are designed from the first sketch rather than arriving with Phase 4. That closes the tension recorded in doc 20's Friday's note 4 — the build still sequences desktop surfaces in Phase 4, but their *invariants* are Phase-0-era design constraints.
3. **GPU scope is slightly narrower here than in doc 19** — native GPU work is the compositor path only, with serious compute in the guest — while doc 19's G1 (native local inference on the reference APU, preemptible at token boundaries) is retained in this document's arbitration model. Read together: inference is native and scheduled; everything beyond inference and compositing is guest work. No conflict, but the boundary is worth stating once, here.
