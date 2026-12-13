# 06 — The Performance Scoreboard: How "Faster Than Others" Becomes a Claim We Can Prove

> **Status:** Proposal — the scoreboard. Fork baseline and task-completion row amended (see the amendments at the end); frozen numbers live in doc 20 §2.

"Freaking fast, faster than others" is the core demand for this OS — and the easiest claim in the project to fake, with cherry-picked benchmarks, untuned baselines, or numbers measured once on a good day. This proposal defines the scoreboard before any code exists: a fixed table of metrics, named Linux baselines (Ubuntu Server, NixOS, Arch Linux), a target for each row, the mechanism meant to produce the win, and the rules that keep us honest. Two principles govern everything below. First, we compete on the metrics that define an agent-native system — booting to a working agent, forking a whole system, rolling back, finding things, completing agent tasks — not on Linux's home turf of raw application throughput, where we will lose at first and say so. Second, every target is a hypothesis, not a promise: where a win rests on a mechanism not yet built, it is labelled speculative, and a row is only "won" when the published harness, run by anyone on the reference hardware, reproduces it.

## The scoreboard

Baselines are minimal, sensibly tuned installs on identical hardware — not desktop installs carrying a GUI we don't ship. Linux figures are indicative ranges for a small x86-64 host (4–8 cores, NVMe); the harness's first job is to replace them with measured numbers. A target must beat the best baseline by enough to matter — a 5% win is noise, not a reason to exist.

| Metric | Linux baseline (indicative) | Target | Why we can win | Confidence |
|---|---|---|---|---|
| Boot to agent-ready (power-on / VM start → agent can accept a task) | 15–40 s (Ubuntu/NixOS server boot + services + agent stack start) | < 3 s cold; < 1 s resumed from snapshot | Almost nothing to start: no legacy service tree, no shell/toolchain warm-up, one Rust agent server, state restored from a content-addressed snapshot | Plausible |
| Idle RAM (system idle, agent resident, no guest running) | ~500 MB–1 GB (server install, before any workload) | < 250 MB | Single-binary services in Rust, no per-service interpreters, no desktop stack, shared immutable store instead of duplicated files | Plausible |
| Fork-a-system latency (create a usable branch of the entire system state) | No native equivalent. Closest: VM clone (minutes) or filesystem snapshot (seconds, data only — not processes, config, and memory as one branch) | < 100 ms to create the branch; < 1 s to a working agent inside it | Copy-on-write over a content-addressed object graph: a fork is a new root pointer, not a copy. Cost grows with what the branch *changes*, not system size | Speculative |
| Rollback latency (return to the last proven-good state) | NixOS generation switch + reboot: ~20–60 s; Ubuntu: no real equivalent (reinstall / restore backup) | < 5 s to previous proven state, including service restart | Rollback is fork run backwards: repoint to a prior root, restart only objects whose versions changed | Speculative |
| Time-to-find (locate a definition, config value, or fact anywhere in the system) | `grep`/`find` over the filesystem: seconds to minutes, and only matches text, not meaning | Structural < 50 ms p95; semantic < 200 ms p95 over 10⁶ objects (split per docs 02/20) | A semantic index over the typed object graph, maintained incrementally as objects change. The agent queries the index; it never scans a filesystem | Plausible |
| Agent task-completion time (fixed set of 20 frozen system tasks, same model, same provider) | Baseline = a coding-agent harness (e.g. jcode or OpenCode) running on NixOS, same tasks | Pass rate + usage per pass vs the single-attempt baseline, pre-registered in doc 20 §2 (≥1.25× pass rate at ≤1.4× usage per pass); the original ≥2× wall-clock target is superseded — see the cleanup amendment | Fork-per-attempt parallelism, instant find, typed tool calls, no time lost to text parsing, stale reads, or agents colliding on one machine. Model "thinking time" is reported separately (see Measurement rules) | Speculative |
| Tool-call latency (one structured system operation, round trip, local) | Shell command spawn + text output parsing: typically 5–50 ms overhead per call, plus parse failures | < 1 ms median, < 5 ms p95 | Typed IPC: the agent calls a function with structured arguments and gets a structured result. No process spawn per call, no text to parse, no guessing from output | Plausible |
| Build/test cycle time (rebuild one component + run its tests, warm cache) | Conventional build on Linux: tens of seconds to minutes; cache behaviour varies by tool | ≥ 30% faster than the same build on the Linux baseline; near-instant (< 10 s) when the content-addressed cache hits | Content addressing makes caching exact: if an object's hash is unchanged, its build and test results are reused, never recomputed on suspicion. Unchanged components are never rebuilt | Plausible |
| IPC throughput (structured messages between local components) | Unix sockets are fast; D-Bus and text-based protocols are not (often 5–20× slower than raw sockets) | ≥ raw Unix-socket throughput for small messages; ≥ 2× D-Bus-class protocols | Zero-copy object passing: large objects are passed by reference into a shared store, not serialised, copied, and deserialised. Small messages travel on a binary typed protocol | Speculative |
| Scheduler latency under agent load (p99 wake-up latency for an interactive / supervisor task while 16 agents work) | General-purpose Linux scheduler degrades measurably under parallel build/agent load; p99 spikes of tens of ms are common | p99 < 5 ms under the same 16-agent load | An agent-aware scheduler knows the difference between a background swarm worker and the one task the supervisor is waiting on, and reserves capacity for the latter instead of treating all processes as equals | Speculative |

## Where the speed comes from

None of the targets come from "Rust is fast" or kernel heroics. They come from *deleting work* Linux does because it was designed for humans and compatibility:

- **No legacy service tree.** A Linux boot starts hundreds of things in case a human or a 1990s daemon needs them. This system starts the agent server, the object store, and the judge interface — everything else starts on demand, in a fork, when a task needs it.
- **Typed IPC instead of text.** The largest tax on agent work today is translation: intent → shell command → text output → parsed guess. Multiplied by thousands of tool calls per task, it dominates wall-clock time. Structured calls with structured results remove the tax — and a whole class of parse-failure retries with it.
- **Content-addressed caching.** When every object is identified by its hash, "has this changed?" has an exact, instant answer. Builds, tests, index updates, and forks become incremental by construction, not by fragile timestamp heuristics.
- **Forks make parallelism cheap.** On Linux, ten attempts means ten containers or VMs, or ten agents fighting over one filesystem. Here, an attempt is a pointer: exploring alternatives becomes nearly free, and the judge spends resources only on the winning branch.
- **An agent-aware scheduler.** Linux schedules processes; this system schedules *tasks with priorities it understands* — coordinator over worker, supervisor-facing over background, deadline-bound test over speculative exploration. The win is latency where someone is waiting, not raw throughput.
- **Zero-copy object passing.** Components exchange references to immutable objects in the shared store. Data is written once and read by whoever holds the capability — never serialised through pipes, files, and parsers en route.

## Where we lose

Honesty section — it stays permanently:

- **Application throughput inside the Linux guest.** Virtualisation plus translation costs real performance — expect roughly 5–20% overhead on CPU-bound work, worse on I/O-heavy work, versus native Linux. Plan: keep the guest thin, pass through storage/network devices where safe, and publish the overhead. Native replacements happen only component-by-component, under the replacement rule (pass the original's tests, beat it on the scoreboard, stay reversible).
- **GPU workloads.** At first, we lose badly: no native GPU driver story, no compute stack, no ML acceleration outside the guest. PCIe passthrough lets a guest reach near-native GPU performance for its own workloads, but the native system cannot schedule or share the GPU intelligently. Plan: passthrough first, native GPU work parked until the core scoreboard is won; local-model inference is explicitly *not* a launch claim.
- **Raw kernel throughput on tuned paths.** Linux has had decades of optimisation in its network and storage stacks; early Rust drivers and a young kernel layer (e.g. Asterinas-class) will lose some raw-throughput benchmarks to it. Plan: concede these rows publicly, measure them anyway, revisit only when a specific workload — not pride — demands it.
- **Hardware breadth.** Fewer drivers means hardware Linux runs on that we won't boot on, for the foreseeable future. Mitigation is only a small reference hardware list, targeted first.

## Measurement rules

1. **Same hardware, same day.** Every comparison runs on one named reference machine, baselines and this OS back to back, from a script anyone can re-run.
2. **The harness is public and frozen.** Benchmark code, the 20 fixed tasks, and baseline configurations live in this repository. Changing a task or retuning a baseline creates a new scoreboard version; old results are never silently overwritten.
3. **Baselines are tuned fairly.** Minimal server installs, obvious junk removed, configurations published. Beating a straw-man Ubuntu desktop install proves nothing and is treated as cheating.
4. **Report distributions, not best runs.** Median, p95, and p99 over at least 10 runs (30 for latency metrics), cold and warm results reported separately. A target counts as met only when the *median* beats it.
5. **Model time is not OS time.** For task-completion, model thinking/API time is logged separately from system time (tool calls, forks, builds, tests). A win from the model having a good day must be shown, not claimed.
6. **Losses are published.** Every row of the table is reported every release, including the rows in "Where we lose." A release that hides a regression is a failed release.
7. **Speculative stays labelled** until the harness reproduces the target on reference hardware three times.

## Risks

- **Benchmark overfitting.** A team (or swarm) optimising for the table will eventually game it — tasks get memorised, caches warmed for the test, not the user. Mitigation: a held-out variant of the task set, rotated periodically, plus one "real workload" row drawn from actual use.
- **The index becomes the bottleneck.** A semantic index over everything must itself be built, kept consistent, and kept fast; a stale or slow index quietly destroys the time-to-find and task-completion wins. Its freshness and latency are internal scoreboard rows.
- **Fork costs hide in writes.** Copy-on-write forks are cheap to create, expensive when every branch writes heavily — write amplification can eat the storage and I/O budget. Fork targets must be measured under write load, not on idle systems.
- **Agent-aware scheduling can starve the wrong thing.** Priority for agent tasks can degrade the supervisor's own responsiveness — the exact failure the metric claims to prevent — if the policy is wrong. The p99-under-load row exists to catch this.
- **Model variance swamps OS gains.** If 90% of a task's wall-clock is model/API latency, even a perfect OS moves the total by 10%. The scoreboard may prove the OS matters less than harness and model routing — an outcome we must be willing to publish.

## Open questions

- What is the reference hardware for v1 of the scoreboard — a specific mini-PC / workstation, or a defined cloud VM shape anyone can rent?
- Who freezes the 20 fixed tasks, and what mix should they be — builds, configuration changes, debugging, multi-agent parallel work?
- Does idle RAM count the Linux guest when it is running but idle, or only the native system? (Proposal: report both, headline is native-only.)
- Is boot measured from power-on, from VM start, or from snapshot resume — and which one is the headline number? (Proposal: VM start, cold, with resume reported alongside.)
- At what win margin does a row count as "won" for marketing purposes — the table says "enough to matter," but the exact threshold (proposal: ≥ 25% or ≥ 2×, depending on the metric) needs Phantom's call.


---

## Amendment 2026-12-13 — external review fixes (see doc 13)

The fork-a-system row above benchmarks against the wrong baseline: VM clones (minutes) and filesystem snapshots (seconds) are not the best Linux can do, and beating them proves little. Research systems on stock Linux already do far better — BranchFS (*Fork, Explore, Commit*, ASPLOS 2026 workshop) creates copy-on-write filesystem branches in under 350 µs with sub-millisecond commits, and CRIU-class checkpoint/restore handles process memory in the low tens of milliseconds for small states.

**Corrections that supersede the fork row:**

- The baseline for every fork/rollback row is the **best available Linux mechanism** (BranchFS-class branching, CRIU-class restore, btrfs/ZFS snapshots — whichever is fastest for that operation), measured on the same hardware, not distro defaults.
- **Fork speed alone is not the moat and is no longer claimed as one.** The claim that survives is narrower and harder: no Linux mechanism today forks *the whole typed system* — code, configuration, services, memory and effect-boundaries — as one coherent, judged, rollbackable unit. Scoreboard rows must measure that whole-system operation against the best *composition* of Linux mechanisms attempting the same thing.
- Where the composed Linux baseline matches the target, the row is lost and published as lost, per this document's own rules.

## Amendment 2026-12-13 — cleanup: the ≥2× task-completion row is superseded

Same Amdahl correction as doc 01's cleanup amendment: the "Agent task-completion time" row's ≥2× median wall-clock target is not achievable by system speed alone when 60–90% of the time is model wait (doc 11). The row's live form is pass rate + usage per pass at a fixed model, per doc 12's amended criterion 3 and doc 20 §2's pre-registration (≥1.25× pass rate at ≤1.4× usage per pass). The IPC row's ≥2× is a different claim (local, no model in the loop) and stands as written.
