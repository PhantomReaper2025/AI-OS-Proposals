# MP-00 — The Master Plan: Synthesis, Decision Register, Build Sequence

*Produced 2026-12-13 by a ten-agent research programme over the AI-OS-Proposals repo (docs 00–21), the live web, GitHub, and the paper literature. This document is the synthesis. The evidence for every decision below lives in MP-01…MP-10 (same directory); this file is the register, the sequence, and the honest remainder. Authority order is unchanged: doc 00 wins every conflict, the proposals' amendments override their original text, and doc 20/21 remain the plan skeleton this programme fleshed out. Nothing here is a build approval — the gates in §3 are Phantom's, and §5 lists exactly what only he, or only measurement, can close.*

*Rules honoured throughout: no money figures anywhere (resource limits are envelopes set by Phantom); no resurrected claims — the ≥2×/≥3× agent wall-clock targets stay dead (Amdahl ceiling ~1.1–1.7× on model-bound work), the human is operator **and** supervisor on a real desktop, and fork commits are typed change-lists applied to current mainline, never snapshot replacements.*

---

## 1. What the research changed

The proposals were architecturally coherent but carried ~90 open questions, unmeasured claims, and one unresolved architectural conflict. The research programme closed every question that evidence can close. Four findings changed the design's centre of gravity and are worth stating before the register:

1. **The microkernel performance objection is dead; the framekernel speed case is weaker than doc 01 assumed.** seL4's IPC round trip is ~1,300–1,450 cycles (~0.4 µs) — the Mach-era argument against hardware isolation no longer holds at modern numbers — while Asterinas's headline 1.08 LMbench figure is single-CPU and partly an artefact of its network stack. The hybrid survives, but with its default flipped: isolation is the default, kernel residency is the earned exception (MP-01). The same transport-over-residency conclusion recurs independently in drivers (MP-07: userspace drivers over shared-memory rings by default) — two domains, one lesson.
2. **The judge, not the fork, is the loop's bottleneck.** Fork creation is cheap (Firecracker-class: <125 ms, ~150/sec); judging takes minutes. Every sizing decision in the loop — worker caps, judge lanes, utilisation targets — follows from that inversion (MP-03).
3. **The GPU cannot give the compositor a true reserved slice — so the guarantee is constructed, not scheduled.** The DRM scheduler has no preemption guarantee to offer; doc 16/19's "display always wins" becomes an engineering construction (static queue assignment, ≤2 ms inference job chunks, frame-boundary preemption) whose p99 must be proven on the target, not asserted (MP-07).
4. **The 60–90% model-wait figure is not a number, it's a denominator.** Trace evidence shows wait-share depends entirely on what you count and over what window; MP-09 replaces the estimate with an instrumentation specification that produces a defensible distribution, and splits model-wait into queue/inference and build/test out of tool execution, where the time actually hides.

## 2. Decision register

Format: **question → decision** (confidence) — evidence home. Every entry's full evidence, citations, and falsifier live in the cited MP document. "Ratify" marks decisions that adopt or refine a doc-20 working position and therefore need Phantom's ratification to become the repo's position (§5, item 1).

### Kernel & isolation (MP-01)

- **Conflict #6 — kernel shape → Ratify doc 20's hybrid with the default flipped:** hardware/WASM isolation for every service; kernel residency is a per-service, Phantom-approved exception granted only on measurable criteria (≥200K boundary crossings/sec sustained, ≥25% end-to-end margin over the isolated version, restart-from-checkpoint semantics, one full isolated release shipped first, automatic demotion on regression) (high). The framekernel as default is rejected on the seL4/Asterinas evidence above.
- **CoreFrame contents → mechanism only, eight areas** (page tables, interrupts, DMA, scheduling primitives, capability primitives, object-graph primitives, IPC fast path, watchdog root), hard gate ≤20K lines Rust + ≤2K asm/arch, zero `unsafe` outside it; the "≤15% of kernel" proportion is demoted to a tripwire, not a target (high).
- **First promotion candidate → the object store's data plane only**; everything else starts isolated (medium).
- **Judge placement → the host trust domain, not an enclave.** SGX-class enclaves are disqualified by their memory ceiling (~128 MB EPC) and measured slowdowns (1.2×–126×); the judge is a host-side process the agents have no path to, per doc 20 §3 (high).
- **Asterinas guest target → still suspended, with a new fact:** Asterinas 0.19 has an early Ostd VMX foundation (~2K unsafe lines, no /dev/kvm yet). The Phase 3 spike must now test hardware-virtualised guests on it; the fork-vs-fresh CoreFrame question stays a Phase 3 spike decision, by design (medium).

### Forkable state & storage (MP-02)

- **Substrate → btrfs for Phase 1 mechanics only** (parity RAID modes banned outright); **native chunk store is the Phase 2 deliverable.** ZFS loses on its out-of-tree/CDDL position; the OSTree/Nix precedent says the object layer must be filesystem-agnostic anyway (high).
- **Process state → fork-at-rest.** CRIU is rejected as a primitive (no GPU/device state, restore coupled to same kernel/peers, restored sockets would breach the external-effects domain); checkpointing is admitted only as an optional per-service accelerator behind typed `Checkpoint` objects (high).
- **Retention → 30 days kept, restructured** into hot/cold/expired tiers; verdicts pinned permanently; per-task storage metered against the ≤1.3× steady-state overhead target (medium).
- **Schema evolution → never migrate.** Additive-only changes with reserved field numbers (the Protobuf/Cap'n Proto/FlatBuffers convergence; eager migration is impossible-by-construction in a content-addressed store); readers upconvert; eager migration exists only as a judged transaction (high).
- **Multi-machine → deferral confirmed.** Consensus adds ~3–5 ms/commit intra-region and is inseparable from judge-trust and effect-fencing problems Phases 1–2 don't solve; formats stay machine-independent and heads are signed from day one as a zero-cost carve-out (high).

### Self-building loop, judge & merge queue (MP-03)

- **Sandbox tiers → Firecracker for unpromoted code, WASM for promoted components; gVisor rejected** (overhead profile wrong for this loop) (high).
- **Loop sizing → 4 workers, 2 judge lanes, speculation window 4,** tuned to hold judge utilisation at 0.6–0.75 — the judge is the constraint, so the loop is sized to it (medium).
- **Judging cadence → every fork fast-gated; winners and merge-queue steps full-gated.** Benchmarks partitioned visible / held-out / fresh, with the visible–held-out gap itself as the contamination signal (SWE-bench evidence: ~3× score inflation, >20% drops after decontamination) (high).
- **Standing approval → an S0→S3 ladder per change class,** driven by measured reversal rate; capability, judge-adjacent, and builder-policy classes are **never graduable**; demotion is automatic on signal (medium).
- **Builder/reviewer disagreement → tests outrank models;** one rebuttal round; a different-model-family adjudicator under a written rubric; unresolved goes to the human with **default reject** (LLM-judge self-preference evidence) (high).
- **Attribution → SLSA-L3-equivalent signed provenance** (in-toto/DSSE) with prompt and policy content-hashes recorded per change; regressions resolved by bisect→replay over that record (high).
- **Merge queue (the doc-17 gap, now specified) →** Zuul-style prefix speculation + a conflict graph (Uber SubmitQueue precedent) + stable piece IDs (Sapling): declared vs discovered dependencies, three-point conflict detection, a queue-local integrated root with single-CAS atomic promotion, attributed ejection with interaction-failure testing, quiet-window and anti-loop guards. Verdict objects are DSSE-signed with 14 field groups; four promotion invariants hold at every step (high).

### Desktop & compositor (MP-04)

- **Reference display → 144 Hz is the scoreboard reference; 60 Hz gets its own, weaker rows.** Per-stage input-path budget ≈8.5 ms median / ≈17 ms p99 keypress-to-photon at 144 Hz, each stage numbered (high).
- **Compositor base → build on pinned Smithay** with a specified typed scene graph. wlroots (C, wrong language boundary), a Hyprland fork (churn, governance), and a fresh compositor (a decade of edge cases) are all rejected with evidence (high).
- **Takeover → layered:** input-on-object is the law (touching an object claims it), plus a spring-loaded global chord and a per-window affordance — designed against mode-error research, taught by the chord's physicality, not a tutorial (medium).
- **Viewing ≠ possession → a three-state claim model** (unclaimed / viewed / claimed) with per-property conflict handling on the Figma/Docs pattern when the AI edits something on screen (medium).
- **Semantic interface → platform-private, versioned,** until two external implementations exist — then standardisation is earned (the LSP sequence, not the AT-SPI one) (medium).
- **Config → a typed object with a round-trippable, generationed text projection.** Dotfiles culture is honoured by making the projection a real, diffable, shareable file — the object stays authoritative (medium).
- **Doc 08's four →** silent merges scored by significance with one-way, loud auto-tightening (thresholds only ever move toward asking); the approval sheet's decision zone is frozen (personalisation may not touch it); permission-undo is stronger than data-undo and must disclose already-exercised effects; the 2-second glance survives only as three signals, not a dashboard (medium).
- **Guest windows → a Rust virtio-gpu cross-domain Wayland proxy** (the WSLg/Sommelier pattern), XWayland inside the guest; **accessibility → AT-SPI2 bridge now, AccessKit/Newton-class native later** (high).

### Native apps & dual interfaces (MP-05)

- **Action granularity → task-shaped, not widget-shaped;** the SDK ships factoring guidelines and reference catalogues rather than leaving convergence to imitation (high).
- **Native badge → ≥90% pass on the category task suite,** run by a conformance service; the judge verifies, a store board hears one reply-first appeal; sanction is demotion, not removal (medium).
- **Canvas-class apps → a two-tier surface contract:** the parity linter binds at commit/state level, not pixel level — an editor's keystrokes are not actions; its document operations are (high).
- **G1 wrappers → three authorship lanes** (platform, vendor, community) with **platform-measured** confidence labels — a wrapper never grades itself (medium).
- **Action catalogue → public envelope now** (the LSP move), **domain vocabularies platform-private** until shipped plus one external implementer (medium).
- **Framework facts:** WIT/Component Model is the interface layer (WASI 0.2/0.3 stable in practice); accessibility trees are confirmed too incomplete to be the semantic interface (doc 18's rejection holds); Apple App Intents and Android AppFunctions are the shipped precedents the catalogue design copies; all catalogue code is generated from schema, never hand-written (high).
- **App inventory (18 classes, full reasoning in MP-05):** G2 build order **Files → Settings → Editor → Runner (terminal's native successor) → Password Manager → Notes → Calendar/Tasks → Mail**. G1-first: media (MPRIS), mail (IMAP/JMAP), image/PDF viewers. **Browser stays G0/G1** (the web is the web). **DAW, video editing, full IDEs stay G0** with file-level G1 only. Office and messaging: G1 via their file/protocol surfaces; photo management G1→G2 candidate after the image viewer G1 proves demand (medium; trigger per MP-05).

### Learning architecture (MP-06)

- **Hypothesis thresholds → evidence-weighted and radius-scaled,** replacing any flat count: PerfFacts at 2 observations; inferred facts, workflows, skills at 3 *independent* observations; **proactive behaviour never promotes on repetition alone** (SPRT grounding) (medium).
- **Confidence decay → per-store half-lives:** PerfFact 14 days, workflow 60 days, inferred fact 90 days, skill re-trial at 90 days, user-stated facts never decay. Decay demotes; it never deletes. Half-lives are policy-owned, not learned (medium).
- **Multi-user → per-user stores over a shared machine-facts store;** no cross-user merging, and the AI never tie-breaks a contradiction between users (high).
- **Portability → the signed provenance/trial record travels; the promotion does not.** A skill re-earns promotion on new hardware, with an abbreviated 2-trial path only when the environment manifest matches (negative-transfer evidence) (medium).
- **Phase 1 minimum → MemoryFacts + PerfFacts only.** Skills and workflows stay gated behind the first learning-curve measurement (high).
- **Promotion pipeline → gates G0–G5 specified,** including 4-of-5 judge-scored fork trials, a probation period, and automatic demotion; **a 7-layer poisoning defence stack** (PoisonedRAG / AgentPoison / MINJA / RobustRAG evidence); **forgetting = tombstone + crypto-shredding + descendant invalidation**; the inspection UI has 8 required views. Learning never mints privilege anywhere in this design (doc 09 holds at every gate) (high).

### Drivers, GPU & hardware (MP-07)

- **Driver residency → transport beats residency:** userspace drivers over shared-memory rings by default; framekernel promotion only on PerfFact evidence (SPDK/CHEOPS, io_uring_cmd, Arrakis/IX, Redox precedent) — the MP-01 conclusion, reached independently (high).
- **Reference target → amended within doc 19's doctrine:** the frozen class is **Strix Halo class** (Ryzen AI Max+ 395, Radeon 8060S 40 CU, 64 GB LPDDR5X-8000, 256-bit unified memory) with a **2560×1440 @ 240 Hz SDR fixed-refresh panel**. Strix Point's 128-bit bus cannot meet the model floors; HDR/VRR are excluded from the latency contract (medium — the class is frozen; the specific unit is Phantom's gate, §5).
- **`unsafe` budget → ≤5% aggregate, 0 in driver logic,** exceptions granted by the judge against named evidence (Asterinas/ixy/Android Rust data); **Rust drivers are accepted at ≥95% of C throughput at merge, ≥98% within two cycles** (measured Rust NVMe gap is ≤6%) (medium).
- **GPU guarantee → constructed, not scheduled:** no true reserved compositor slice exists in the DRM scheduler, so G0's win is built from static queue assignment + ≤2 ms G1 job chunks + frame-boundary preemption; its p99 is a Phase 0/4 measurement, not a claim (high).
- **Discrete GPUs → VFIO passthrough permanently** (measured overhead 0.4–1.6%, vs ~60–65% throughput for virtio-gpu GL paths) (high).
- **Local model class → dense ≤32B with a ≥8 tok/s floor; 14B is the interactive default; 30B-A3B-class MoE ≥40 tok/s; 70B dense is routed to the API by policy,** not attempted locally (medium).
- **Two-GPU → gated "target class two," later,** on a year of PerfFact evidence; **re-targeting is Phantom's doc-12 gate** and requires a side-by-side scoreboard pack; the virtio beachhead is restricted to OASIS 1.3-standardised device types, with Thunderclap-derived IOMMU rules (ATS off, per-device bounce buffers, strict translation) (high).

### Security, capabilities & verification (MP-08)

- **Auto-mint line → start strict; loosen only per (object-type, action, origin) triple,** on trace data, with automatic reset on anomaly. Android's group auto-grant failure and TCC friction are the controlling evidence; there is no global "trusted app" state (high).
- **Trusted core → mechanism only** (mint / check / revoke / taint / audit), ≤10K lines with the checker itself ≤3K; policy and the vault live *outside* as narrowly-capable services (seL4/Capsicum/Zircon accounting) (high).
- **Guest broker → no replayable bearer tokens.** Broker-held, live-checked handles; Biscuit-style tokens only as a fallback and then only with expiry + audience + session binding + proof-of-possession (high).
- **Judge keys → TUF-shaped:** 2-of-3 offline root, a rotating operational key, timestamped revocation (the Sigstore/TUF model) (high).
- **Approval prompt → a five-field polymorphic card** — action, asker, origin badge, blast radius, Allow-once / Allow-for-task / Deny — designed against the warning-fatigue literature to be judgeable in under ten seconds (medium).
- **Doc 07's five →** three tiered soak lines (fast/stable differ in probation, not in gates passed); core health contracts require **independent authorship** (DO-178C precedent — the component's author is a weak witness); replay privacy splits three ways (hash-and-refetch for public inputs, encrypt sensitive ones, never record secrets); the "core" list is **criterion-based and signed**, not a hand-maintained list that can be gamed (medium).
- **Verification stays exactly at doc 07's amended scope:** TLA+ full state-machine verification for the watchdog chain; a machine-checked model + property testing (proptest/Bolero/Kani) for the capability checker; two invariants proved over the fork core. Doc 20 §7's three state-domain invariants are restated as mechanically checkable properties INV-1/2/3 (user data never a rollback target; no real external effect from a fork; no un-judged root becomes mainline) and wired to the judge (high).

### Scheduling & the Model Service (MP-09)

- **The wait-class question → answered by instrumenting, not estimating.** 100%-capture tracing in the harness and the Phase 1 coordinator; MODEL-WAIT split into QUEUE and INFER; BUILD-TEST split out of tool execution (trace evidence: tool calls over a minute are ~4% of calls but ~85% of tool time — the long tail is where the truth is); a distribution is publishable only at ≥300 tasks / ≥100 swarm-hours with a ±5-point bootstrap confidence interval. OpenTelemetry GenAI conventions are adopted **by name only** (still Development status) (high).
- **Budgets → dual ledger:** native per-provider tokens (the in-uncached / in-cached / out triple) are what enforcement counts; reference-tokenizer credits exist for reporting only. Tokenizers provably differ across providers, so a single internal unit cannot be the enforcement unit (high).
- **Losing forks' in-flight calls → cancel at the kill barrier,** harvest the partial stream into the store as an *untrusted* artifact, charge actual usage once, to the loser/intent. This **narrows doc 11's "never killed mid-stream"** — see the amendment flag in §2.1 (medium).
- **Judge spot-checks → risk-tiered sampling (100% / 25% / 5%)** with random sampling inside every tier and automatic escalation on any hit (predictive-test-selection precedent) (medium).
- **Local inference → GPU class stays G1 (doc 19); CPU-side it gets a new class, P1.5 MODEL-LOCAL,** between Judge and Swarm; routing policy specified (privacy-mandated → local; frontier-class → API; fast/cheap decided by measured completion time and thermal headroom). vLLM's continuous batching and paged KV transfer as *latency-stability* techniques — its datacenter throughput multipliers do not transfer to one APU and are not claimed (high).
- **Parked ≤64 KB → plausible for the continuation record only.** Firecracker/SnapStart/CRIU/Wizer numbers support the record size; wake cost scales with working-set size and must be published as its own row, not folded into the 64 KB claim (high).

### Phase 0 + Phase 1 blueprint (MP-10)

- **Phase 0 = 13 measurements** (the 10 scoreboard rows + fork storage behaviour, judge overhead, early-exit saving), one methodology fixed once (LMbench/Phoronix practice, the USE method, coordinated-omission correction). Note: doc 20 contains no literal "[MEASURE IN PHASE 0]" strings — MP-10 enumerated its implicit markers; the list in MP-10 §1 is now the canonical Phase 0 list (high).
- **Host → raw QEMU over libvirt; a minimal non-NixOS host for the spike** (the host is scaffolding; the NixOS discipline lives in the guest definition) (medium).
- **Guest → a NixOS flake** with build-asserted state confinement (the build fails if state escapes the CoW volume), a non-root `builder` account running the harness as a service; nixosTest is scoped to image tests only, not used as the judge (high).
- **Fork/rollback → a flat btrfs layout** (qgroups off, per kernel docs), the head pointer in a small SQLite store, fork and rollback as exact scripted step sequences with seven named failure modes and their handling (high).
- **Judge → host-only process,** verdicts as a specified JSON schema, the runner implementing race + merge-queue + early-exit per MP-03; **golden-output specs written for all 10 Phase-1 tasks** (artifact, comparison, tolerance per task) (high).
- **The ratio → pre-register R_p ≥ 1.25 AND R_u ≤ 1.40** (pass-rate ratio and usage-per-pass ratio, 4 attempts vs 1, same model, 3×10 runs per arm). MP-10's arithmetic matters: raw parallelism *fails* this (R_u 1.58–2.1); it becomes passable only through the early-exit detection fraction (f ≤ 0.55–0.83). A ceiling contingency is pre-registered alongside, so a miss is a measurement result, not a renegotiation (high).

## 2.1 Refinements and proposed amendments this programme introduces

Research surfaced four places where the evidence refines — never contradicts — the repo. They are recorded here so none of them slips in silently:

1. **Doc 20's hybrid, default flipped (MP-01).** Doc 20 admitted a named set of first-party services to kernel residency up front, with isolation the default for everything else; the evidence says residency itself should be earned per service — CoreFrame is the only resident by default, every other service starts isolated and is promoted only on measured benefit plus Phantom's approval. This is the single largest ratification Phantom is asked for (§5.1).
2. **Doc 11 narrowed (MP-09).** "A paid-for response is never killed mid-stream" becomes "…never killed for budget exhaustion on a *live* fork" — a *killed* fork's in-flight calls are cancelled at the barrier. The original wording would have forced the loop to fund dead work.
3. **Doc 19's target class, specified (MP-07).** "Ryzen AI / 8000-class" becomes the Strix Halo class with a named panel contract. Within doc 19's one-target doctrine; the freeze itself is Phantom's gate.
4. **Doc 20's Phase 0 list, made canonical (MP-10).** The 13-measurement enumeration replaces doc 20's prose markers.
5. **Phase 3 spike scope hardened (MP-01 Q6).** Beyond doc 20 §5's boot + fork numbers, a kernel candidate that cannot do hardware-virtualised guest execution fails the spike regardless of fork numbers.
6. **Merge-queue mechanics made explicit (MP-03 §6, following doc 20 §3).** Integration lands on a queue-local integrated root with atomic promotion; this supersedes the literal "integrated onto mainline" phrasing of doc 05's amendment. Every safety property of the amendment (one at a time, re-judged per integration) is preserved.
7. **G2 build order re-sequenced (MP-05).** Files → Settings → Editor → Runner → Password Manager → Notes → Calendar/Tasks → Mail supersedes doc 21's priority-list order. Tiers are unchanged; the order changes because the mail wrapper validates the catalogue first and the password manager's capability fit earns its early slot.
8. **First native device set corrected (MP-07 §11).** Storage + network + console + GPU — correcting doc 20 §1's condensed "GPU deferred," following doc 19's own answer (the compositor needs the GPU from the start).
9. **Learning sequencing pulled forward (MP-00 §3).** The full promotion pipeline runs in shadow mode from Phase 2 (its stores begin in Phase 1), earlier than docs 20/21's Phase 4 placement. Shadow mode means no learned behaviour goes live before Phase 4's gates; the pipeline is exercised, not trusted, from Phase 2.

## 3. Build sequence and gates

Doc 20's phase skeleton stands. What follows is that skeleton with this programme's decisions hung on it, dependencies made explicit, and each gate stated as entry → exit. Doc 12's kill criteria apply at every gate, unchanged.

**Phase 0 — Measure (no system code).**
Build: the benchmark harness (MP-10 §1 method), the wait-class instrumentation (MP-09) inside a stock harness on stock Linux, the golden outputs for the 10 tasks.
Exit gate: all 13 measurements published with method; scoreboard rows frozen **as definitions** (including row 10, the learning curve — frozen as a definition now, first measured in Phase 4, per doc 20's note); the ratio R_p ≥1.25 / R_u ≤1.40 written down; the reference target class named (MP-07).
Kill: baselines cannot be measured, or the scoreboard cannot be frozen to ≤10 rows → the project does not proceed (doc 12).
*Depends on: nothing but Phantom opening the Phase 0 envelope.*

**Phase 1 — The loop on Linux.**
Build: MP-10's blueprint end-to-end — raw-QEMU host, NixOS guest on the flat btrfs layout, fork/rollback scripts, host judge, coordinator with race + merge queue + early-exit (MP-03), Model Service v1 with dual-ledger budgets and parked-state records (MP-09), capability scoping in its Phase 1 form (MP-08), learning limited to MemoryFacts + PerfFacts (MP-06).
Exit gate: fork <10 s, rollback <30 s, the ratio met on the 10 tasks, one broken change rejected, one rollback demonstrated, three state domains tested (user data survives; no fork fires a real external effect).
Kill: doc 12's criteria, verbatim in force.
*Depends on: Phase 0 exit + the host gate (§5.2). This is the phase the whole design is staked on: if fork+judge+measured-win doesn't work on Linux, nothing native is justified.*

**Phase 2 — The native layer on Linux.**
Build: the native chunk store and typed object graph (MP-02) replacing the filesystem-as-interface for system state; components as doc-10 objects with MP-08's capability model made first-class; the compositor and desktop *designed and begun* on Smithay (MP-04) — its invariants are Phase-0-era constraints (doc 21), even though its surfaces complete in Phase 4; the app-framework SDK with the action-catalogue codegen (MP-05) and the first G2 apps (Files, Settings) as its proving ground; the full learning promotion pipeline in shadow mode.
Exit gate: find/context rows beat the Phase 1 filesystem baseline by ≥50% with no fork/rollback regression (doc 20); the store holds its ≤1.3× overhead target; INV-1/2/3 checked by the judge on every promotion.
Kill: doc 20's Phase 2 criterion — revert to the filesystem projection and kill the native-object ambition for this cycle.
*Depends on: Phase 1 exit. Desktop design work may run parallel to Phase 1; nothing else here may.*

**Phase 3 — The native-core gate (one month, measurement only).**
Build: the CoreFrame spike — extract-vs-fresh decided by measured boot + fork numbers (MP-01); the Asterinas VMX test for hardware-virtualised guests; driver work strictly per MP-07 (virtio beachhead already live; NVMe first if and only if the gate passes).
Exit gate: go only if the native core wins ≥3 scoreboard rows that matter and loses no critical containment property. **No-go is a success outcome:** Linux stays the core permanently and the project's identity is the layers above it.
*Depends on: Phase 2 exit. Phantom ratifies the go/no-go with the numbers in front of him (§5.1 applies to the hybrid's final form here).*

**Phase 4 — The computer.**
Build: desktop surfaces complete (MP-04), supervisor workspace inside the desktop (docs 08/16), the G2 app sequence (MP-05: Editor, Runner, Password Manager, Notes, Calendar, Mail), G1 wrappers for the guest's top apps, the learning system fully live with its day-1/30/90 curve running (MP-06), GPU arbitration validated at p99 on the target (MP-07).
Exit gate: the only one that finally matters — **Phantom runs one real workload on it for two consecutive weeks and keeps using it without being asked** (docs 12/16/20). Plus the learning curve measured against its frozen definition.
*Depends on: Phase 3's outcome (either way — the layers above are built on whichever core the gate chose).*

## 4. Build inventory (tiers and order)

**Kernel/core (Phase 3-gated):** CoreFrame (8 mechanism areas, MP-01) — nothing else kernel-resident without a promotion grant.
**Layer 1–2 services (Phase 2):** Object Store (data plane = sole initial promotion candidate), Capability Manager/Vault, Component Registry, Scheduler, Model Service, Judge Interface, Fork/Timeline Manager, Semantic Indexer — all doc-10 components, isolated by default.
**Drivers (MP-07 order):** virtio beachhead (blk, net, gpu, console, input, rng, fs, snd — OASIS 1.3 types only) from Phase 1; bare-metal, post-gate only: NVMe → xHCI + mainstream Ethernet → nothing else without a new gate. Discrete GPU: VFIO passthrough, permanently. Never rewritten: firmware, microcode, shader compilers, vendor blobs, guest internals (doc 21).
**Desktop (design from Phase 0, surfaces Phase 4):** Smithay-based compositor, input path, window/workspace manager, notification/activity system, supervisor workspace, AT-SPI2 bridge.
**Apps (MP-05 order):** G2 — Files, Settings, Editor, Runner, Password Manager, Notes, Calendar/Tasks, Mail. G1 — media (MPRIS), mail (IMAP/JMAP), image/PDF viewers, office and messaging via file/protocol surfaces. G0 — browser (with G1 surfaces), DAWs, video editors, full IDEs, the long tail.
**Learning (MP-06):** Phase 1 — MemoryFact + PerfFact stores only. Phase 2 — promotion pipeline in shadow. Phase 4 — full pipeline live, curve running.

## 5. NOT SOLVABLE BY RESEARCH

Everything above is closed. What follows is not — and this plan does not pretend otherwise. Each item names exactly what closes it.

1. **Ratification — Phantom, personally.** The register's decisions are evidence-backed recommendations; five need his explicit word to become the repo's position: (a) conflict #6's hybrid *with the flipped default* (MP-01); (b) the doc-11 narrowing (MP-09); (c) the Strix Halo target freeze (MP-07); (d) doc 06's "won" margin — what size of win counts as won is a values call no paper can make; (e) enabling each standing-approval level (S1–S3) in his deployment (MP-03). *Closes when: Phantom rules on each, in the repo.*
2. **The host gate — Phantom.** Phase 1 needs a machine in the frozen class; none exists until he opens that gate. Research specified the class and the setup to the command level; it cannot conjure the hardware. *Closes when: the host exists.*
3. **Resource envelopes — Phantom, per phase.** Sizes are his alone and deliberately absent from every document in this programme. *Closes when: he sets each phase's envelope at its gate.*
4. **The real wait-class distribution — measurement.** The 60–90% figure remains an estimate until MP-09's instrumentation runs on real swarm traces (≥300 tasks / ≥100 swarm-hours). No literature number substitutes: published traces are other people's workloads. *Closes when: Phase 0/1 publishes the measured distribution.*
5. **Every scoreboard baseline — measurement.** All 10 rows, plus fork-storage behaviour, judge overhead, and the early-exit saving (MP-10's 13), exist only when measured on the named target with the frozen method. *Closes when: Phase 0 publishes them.*
6. **The Phase 1 ratio's passability — measurement.** R_p ≥1.25 / R_u ≤1.40 is pre-registered and arithmetically *fails* without early-exit landing in its band (f ≤0.55–0.83). Whether real tasks behave that way is empirical. *Closes when: the spike runs.*
7. **The WASM tax — measurement.** Conflict #2's hybrid assumes the isolated tier's overhead is small enough to be the default; the actual tax on *these* components is a Phase 0/2 benchmark, not a literature value. *Closes when: measured on the first real components.*
8. **Fork-vs-fresh CoreFrame, and the <10 ms full-system fork — the Phase 3 / Phase 2 spikes.** Both are deliberately measurement-gated in the design itself; research narrowed them (Asterinas 0.19's VMX state, BranchFS's numbers being for a different operation) but cannot settle them from a desk. *Closes when: the spikes run.*
9. **The GPU p99 — measurement on the target.** MP-07's constructed G0 guarantee is sound in design; its frame-time p99 under real mixed load exists only on the frozen hardware. *Closes when: Phase 4 validates it (with a Phase 0 spot-check on the bare target).*
10. **The learning curve — longitudinal measurement.** Whether the AI is measurably better at its job at day 90 than day 1 is the vision's central empirical claim, and only the frozen 30-task protocol, run over real time, answers it. *Closes when: Phase 4's curve completes.*
11. **The voluntary-use verdict — Phantom, living with it.** Two weeks of real work, unprompted continued use. No proxy metric substitutes; three reviewers and this programme all converge on it as the final gate. *Closes when: the trial runs.*
12. **Lattice — deferred by design.** Its gate (doc 03, adopted in doc 20) can only be evaluated on a mature Rust system that doesn't exist yet. Research correctly leaves it asleep. *Closes when: post-Phase-3 measurements exist — not before.*

**The bottom line:** research has taken this design as far as research goes — every question evidence can answer is answered above, with the receipts in MP-01…MP-10. What remains is twelve items: five rulings, one machine, a set of envelopes, and a sequence of measurements that starts with Phase 0. The next move is not more planning. It is Phantom's word on §5.1, and then Phase 0.
