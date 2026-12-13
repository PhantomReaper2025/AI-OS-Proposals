# AI-OS-Proposals

Design proposals for a clean-slate, AI-native operating system — **not** an AI-maintained Linux.

The goal, in Phantom's words: something genuinely new — the best, most upgradable and most comfortable AI OS, where a human can use it too, and it's freaking fast: faster than the other Linuxes, stabler, and more awesome. Every one of those claims has to be *measurable*, or it doesn't ship.

Produced 2026-12-13 by a 12-agent proposal swarm, from the design talk that preceded it. Status: **design exploration only — no build approved, no build started.**

**External review applied 2026-12-13:** an outside reviewer (Claude) read the full set and found real flaws — data loss in the original fork-commit model, no recombination path for split work, a wrong Phase 1 metric, overstated Asterinas readiness, and an unfunded verification budget. The review, Friday's source-checked reconciliation, and the resulting amendments to docs 01, 02, 05, 06, 07 and 12 are in [13 — External review and reconciliation](13-external-review-claude-2026-12-13.md). Where an amendment and an original section conflict, the amendment wins.

**North star corrected 2026-12-13 (later the same day):** Phantom clarified the vision itself — see [00 — The Vision: North Star](00-vision-north-star.md). The OS is a general-purpose system with its own self-learning AI built in, with **two first-class users**: a human who uses the PC manually through a real desktop, and the OS's own AI operating the same system natively (OS-level interfaces, not MCP-style screenshot/mouse control). It is not an OS for Friday or any existing agent. **Doc 00 supersedes locked decisions 1–2 below and reframes doc 08; where anything in this repo conflicts with doc 00, doc 00 wins.**

**Second external review + two new proposals, 2026-12-13:** ChatGPT re-read the full repo after the vision correction and revised its earlier quick assessment — filed verbatim with Friday's reconciliation as [14 — External review: ChatGPT](14-external-review-chatgpt-2026-12-13.md). Mostly convergence with doc 13, but it found a real hole: doc 00 makes self-learning central and no proposal owned it. Phantom ordered both gaps closed — [15 — The Learning Architecture](15-learning-architecture.md) and [16 — The Human Desktop](16-human-desktop.md) were written the same day.

**Third external review + two more proposals, 2026-12-13:** ChatGPT's second pass ([17](17-external-review-chatgpt-2-2026-12-13.md)) was written against a stale snapshot — it read docs 00–13 and missed 14–16 entirely — but contributed the first concrete resolution proposed for conflict #6 (hybrid: tiny trusted kernel, isolation by default, promotion only on measured benefit; recorded as a proposal, decision still Phantom's), plus state domains as a formal invariant and merge-queue mechanics. Its two genuine remaining gaps were closed the same day: [18 — The Native Application Framework](18-native-application-framework.md) and [19 — Hardware & GPU Architecture](19-hardware-and-gpu-architecture.md). Also on 2026-12-13, at Phantom's instruction, **all money figures and money constraints were removed from every document in this repo** — money decisions are Phantom's alone and are not recorded here; resource limits are stated as envelopes he sets.

**Cleanup pass, 2026-12-13:** every document now carries a status header (canonical / proposal / gated / superseded-in-part / review record / plan); docs 01 and 06 gained cleanup amendments superseding their original ≥3× / ≥2× wall-clock targets per doc 13's Amdahl reconciliation; the conflict list below now records doc 20's decisions and their ratification status instead of presenting them as untouched.

**Master plan programme, 2026-12-13:** Phantom ordered a full research pass over everything — every open question, every constraint, against primary sources (papers, official docs, GitHub, benchmarks). The result is the [masterplan/](masterplan/MP-00-master-plan.md) series (MP-00 synthesis + MP-01–MP-10 domain dossiers, ~44,000 words, URL-cited): **63 register decisions** closing every research-solvable question in docs 01–19, 18 per-app-class verdicts, 13 Phase 0 measurement specs and 10 golden-output task specs. Four findings moved the design (see MP-00 §1/§2.1) — most importantly, conflict #6's hybrid survives with its default *flipped*: isolation is default, kernel residency the earned exception. What research cannot close is listed honestly in MP-00 §5: five Phantom rulings, the host gate, the envelopes, and the measurements only Phase 0 and real time can produce.

## Locked decisions (from the design talk, not up for re-litigation inside the proposals)

1. **Two first-class users** *(corrected by doc 00, 2026-12-13; originally "agent-primary, human as supervisor only")*. The human uses the PC manually through a real desktop; the OS's own AI uses the same system natively. Neither is a degraded mode of the other.
2. **Human = operator *and* supervisor.** Hands-on desktop use for the human's own work, plus the time-travel supervisor view (intent in, branches and verdicts out; approval and undo on a timeline) for overseeing the AI's work.
3. **Forkable state.** The whole system branches cheaply; agents work on forks, never on the live mainline.
4. **Linux is a guest, not the foundation.** Legacy apps run in an isolated compatibility box.
5. **"Better" is a scoreboard.** Boot, fork, rollback, find, task-completion, usage — measured against tuned Ubuntu / NixOS / Arch on the same hardware, losses published.

Branch resolution, as decided in doc 20 §1 (working position, awaiting Phantom's ratification): *race mode* — competing attempts at the same task, winner-takes-all, the winner's change-list applied to current mainline by the judge; *merge-queue mode* — complementary pieces integrated one at a time, re-tested, promoted atomically. Losers stay archived on the timeline and can be mined later by deliberate cherry-pick. No automatic merging of system states.

## The proposals

| # | Document | One-line verdict |
| --- | --- | --- |
| 00 | [The Vision: North Star](00-vision-north-star.md) | Phantom's corrected vision (2026-12-13): a general OS with its own self-learning AI; human on a real desktop + AI operating natively, one shared state; beats Fedora, Arch+Hyprland and MCP PC control. Supersedes everything it conflicts with. |
| 01 | [Core architecture](01-core-architecture.md) | Five-layer native world on a Rust framekernel (Asterinas-style discipline, TCB ≤15%) — but the Linux ABI is rejected as the *native* interface; it belongs to the guest. |
| 02 | [Forkable state & storage](02-forkable-state-and-storage.md) | One content-addressed typed object graph; a system is a head pointer, so forks are O(1), rollback is a pointer move, and storage costs only what changed. |
| 03 | [A new programming language — "Lattice"](03-new-programming-language.md) | Yes to a new AI-native language — but gated: Rust builds everything first; Lattice is adopted component-by-component only where it beats Rust on a frozen scoreboard. |
| 04 | [Rust-everything & drivers](04-rust-everything-and-drivers.md) | Literal Rust-everything is rejected (firmware blobs, GPU). Rust-only for native code, virtio as the driver beachhead, Linux drivers rented via IOMMU-isolated guest passthrough. |
| 05 | [The self-building loop](05-self-building-loop.md) | Intent → coordinator task graph → fork-per-worker swarm → host-side judge → reviewer model → human approval, with hard resource stops and structural anti-gaming rules. |
| 06 | [Performance scoreboard](06-performance-scoreboard.md) | A 10-row benchmark table vs tuned Linux baselines, every row labelled Plausible or Speculative — plus the honest losses (guest apps, GPU) published up front. |
| 07 | [Stability & verification](07-stability-and-verification.md) | "Stabler" is earned mechanically: isolated components restart from proven checkpoints, the main timeline contains only gate-passed states, formal verification is spent on exactly three small targets. |
| 08 | [Human supervisor UX](08-human-supervisor-ux.md) | Phone-first loop — ask, watch forks, read the judge's plain-language verdict, approve or undo — with push notifications rationed to decisions, money and breakage. Oversight mode only; the desktop is doc 16. |
| 09 | [Security & capabilities](09-security-and-capabilities.md) | No root, no ambient authority: task-scoped, time-boxed, attenuation-only capabilities; vault-brokered secrets; prompt injection treated as an OS-level threat that cannot mint privilege. |
| 10 | [Upgradability & components](10-upgradability-and-components.md) | Every service is a stateless, typed-interface component (WASM by default, native Rust for the trusted core) — live upgrade is a pointer flip, downgrade is the same flip backwards. |
| 11 | [Scheduling & resources](11-scheduling-and-resources.md) | Waiting is the normal state: model-waiting tasks park at ≤64 KB, the *fork* is the unit of budgets, and an OS-level Model Service owns all provider calls, rate limits and usage. |
| 12 | [Roadmap & red team](12-roadmap-and-red-team.md) | 9–15 months part-time *if* it goes the distance — and the strongest honest case that it fails. Verdict: worth it only as a capped research bet with kill criteria written in advance. |
| 13 | [External review: Claude](13-external-review-claude-2026-12-13.md) | Review record — the first outside review; its fixes became the amendments in docs 01, 02, 05, 06, 07, 12. Not a build input. |
| 14 | [External review: ChatGPT](14-external-review-chatgpt-2026-12-13.md) | Second outside review, post-vision-correction: mostly convergence with doc 13, one genuine find — self-learning was central to doc 00 and owned by no proposal. |
| 15 | [The Learning Architecture](15-learning-architecture.md) | Learning as memory engineering, not training: four typed stores as versioned doc-02 objects, promoted only through judged fork trials, capability-free per doc 09, forgettable by design. |
| 16 | [The Human Desktop](16-human-desktop.md) | A real desktop held to Fedora's polish and Hyprland's feel: one shared state with two projections (human spatial, AI semantic), takeover as a physical law, doc 08's oversight as a workspace inside it. |
| 17 | [External review: ChatGPT, second pass](17-external-review-chatgpt-2-2026-12-13.md) | Third outside review — written against a stale snapshot (it read docs 00–13, missing 14–16), but with real contributions: a hybrid position on conflict #6, state domains as a formal invariant, merge-queue mechanics. |
| 18 | [The Native Application Framework](18-native-application-framework.md) | One app, two interfaces: a single state schema + typed action catalogue in the doc-02 graph, with the GUI and the AI's semantic interface generated as two projections — parity compiler-checked, dual-edit conflicts as objects the AI never wins by speed. |
| 19 | [Hardware & GPU Architecture](19-hardware-and-gpu-architecture.md) | One frozen reference target (AMD APU / unified memory; breadth is a non-goal); the GPU's three jobs under strict arbitration — display frames preempt everything, inference yields at token boundaries, the guest gets virtio-gpu only. |
| 20 | [Master Build Plan](20-master-build-plan.md) | Grok's complete build plan, written at Phantom's request after reading docs 00–19: every conflict decided (hybrid on #6), Phase 0–4 fully specified, gates tickable, kill criteria intact. A plan, not an approval — Phase 0 still needs Phantom's go and the host gate stands. |
| 21 | [System Inventory & Rewrite Plan](21-system-inventory-and-rewrite-plan.md) | Grok's companion to doc 20: every layer, service, driver class and app tier named — virtio beachhead, NVMe-first bare metal, G0/G1/G2 app tiers, the measured-replacement rewrite rule, and the never-rewrite list. |

## Where the proposals agree

- Rust-first for native code; a new language, if any, earns its place later (03 + 04).
- The judge — tests, benchmarks, permissions, scoreboard — lives outside anything the agents can edit (05 + 07 + 09).
- Forking + judged promotion (race mode winner-takes-all; merge queue for complementary pieces) + archived losers; nobody proposes automatic state merging (02 + 05 as amended, used by 01, 07, 08, 12).
- Linux's ecosystem is rented (guest, drivers, apps), never rebuilt and never foundational (01 + 04).
- Claims discipline: the OS may only call itself faster/stabler about metrics it has measured and won (06 + 07).

## Where they conflict — flagged, not hidden

1. **Fork latency targets differ by scope.** 02 targets <1 ms for the store-level fork (a pointer), 01 targets <10 ms for a full system fork, 06 sets <100 ms on the public scoreboard, and 12's Phase 1 spike accepts <10 s on stock Linux. These are four different operations wearing one name. **Status:** decided in doc 20 §1 (four named tiers, one per operation) — awaiting Phantom's ratification.
2. **WASM components vs native speed.** 10 makes WASM the default component tier; 01 and 06 prize function-call-speed native services for the scoreboard. 10's hybrid (WASM default, native for the trusted core) is the proposed resolution, but the WASM performance tax has never been measured in this design. **Status:** decided in doc 20 §1 (hybrid; promotion on a measured margin) — awaiting Phantom's ratification; the WASM tax measurement itself remains a Phase 0/2 task.
3. **Rust-only vs Lattice.** 04 says Rust-only for native code; 03 designs a successor language. The staged gate in 03 (Lattice must beat Rust by +15 pts agent success, ≥30% fewer repair loops, within 10% performance) is the proposed resolution. **Status:** the gate is adopted as the standing rule in doc 20 §1 — awaiting Phantom's ratification.
4. **Ambition vs the red team's cap.** 01–11 design the full system; 12 concludes the whole thing is only worth doing as a capped bet (a hard envelope to the Phase 1 gate — set by Phantom and not specified here — a 90-day kill clock, and a KVM host that doesn't exist yet and isn't authorised). **Status:** doc 20 §1 accepts doc 12's position in full. The call itself — opening the Phase 1 envelope and the host gate — remains Phantom's and has not been made.
5. **Sequencing.** 12 spikes the loop (fork + judge + one benchmark win) on stock Linux first; several other proposals assume native components early. **Status:** decided in doc 20 §1 — doc 12's order (Linux spike first) is the plan's sequence; awaiting Phantom's ratification.
6. **Two kernels: speed vs containment.** *(Added 2026-12-13, from the external review in doc 13 — the original list missed this.)* 01's framekernel puts services in one address space for function-call speed, trusting Rust's language boundary. 04, 07 and 10 isolate drivers and services behind hardware boundaries so a crash stays contained. Both benefit claims cannot be held at full strength simultaneously: language isolation is not hardware isolation. **Status:** hybrid proposed in doc 17 and adopted as doc 20 §1's working position (tiny CoreFrame, isolation by default, promotion only on measured benefit plus Phantom's approval). The tiering decision itself is still Phantom's to ratify.

## Reading order

Start with **00** (the vision), then **06** (what "better" means), **01** and **02** (the machine), **05** (how it builds itself), **16** (what Phantom actually touches — the desktop; 08 is its oversight workspace), **20** and the masterplan series (how it gets built), and **12** last (the roadmap, the kill criteria, and why it might fail). The rest are deep dives per layer.

## Provenance

Each document was written by an independent agent working only from the locked decisions above — disagreements between documents are genuine and are listed, not smoothed over. The predecessor plans (NixOS + OpenBot, and the jcode edition) live outside this repo; this repo supersedes their *approach*, not their safety principles — the external judge, rollback-for-everything, and narrow permissions all survive from them.
