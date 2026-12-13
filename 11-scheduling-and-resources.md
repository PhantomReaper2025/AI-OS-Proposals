# 11 — Scheduling & Resource Management for an Agent OS

> **Status:** Proposal — load-bearing (scheduling & the Model Service).

Every existing scheduler assumes runnable threads want the CPU. In an agent OS the dominant state is neither running nor disk-blocked — it is *waiting on a model*: a typical swarm task's wall-clock is roughly 60–90% waiting on LLM responses, 5–20% on builds and tests, under 10% executing code. Linux charges for that waiting anyway — a waiting agent is a full process with megabytes resident, woken to discover it has nothing to do. Across dozens of forks each running a swarm, process-per-agent scheduling collapses — not on CPU, but on memory, wake storms, and unaccounted spend, because the priciest resource an agent consumes (API tokens) is invisible to a conventional kernel. This proposal makes waiting a first-class, near-free state, makes the fork the unit of accounting, and pulls model calls, build caching, and cost budgets into the OS.

## Proposal

### 1. Declared wait-classes and the Parked state

Every schedulable unit is an **agent task** with a runtime-assigned wait-class (never self-declared):

- **COMPUTE** — executing code, compiling, running tests.
- **IO** — waiting on disk, network, or a child process.
- **MODEL-WAIT** — waiting on an LLM response (1–120 s).
- **HUMAN-WAIT** — waiting on a supervisor approval (seconds to days).

MODEL-WAIT and HUMAN-WAIT tasks go **Parked**: their working set is frozen into the content-addressed store via the same copy-on-write machinery that forks system state, the address space is unmapped, and what stays resident is a continuation record — task and fork ID, capability set, wake condition, resume token. Target: **≤ 64 KB resident per parked task, zero scheduler presence, zero timer entries**. Wake is event-driven, never polled: the Model Service (below) owns the socket, posts the result into the task's mailbox, and enqueues one resume. One limit applies: a cap of 10,000 parked tasks per machine.

### 2. The fork is the accounting unit

Resources are charged to **forks**, not tasks, because forks are what the supervisor creates, judges, merges, and kills:

- **Memory:** copy-on-write against the parent snapshot; a fork is charged only for pages it dirties, so 50 forks of a 2 GB image cost 2 GB plus deltas, not 100 GB. Hard cap per fork (default 4 GB dirty); hitting it freezes the fork rather than pressuring the host into swap.
- **CPU:** a token bucket in core-milliseconds with burst allowance. Forks may borrow idle capacity from each other, never from reserved classes.
- **Model usage:** a token budget enforced by the Model Service — kernel-visible, because this is the resource a swarm burns fastest and least visibly.
- **Lifetime:** a TTL (default 1 hour). Expiry means checkpoint-and-justify: renew with evidence of progress, or be snapshotted and parked wholesale.

Runaway handling is mechanical: soft limit → throttle and notify the coordinator; hard limit → checkpoint, kill, leave a tombstone the supervisor can inspect or resurrect. No agent can take down siblings sharing none of its budget.

### 3. Priority model

Four strict classes, preemptive between, fair within:

1. **P0 — Human-facing:** supervisor UI, approvals, interactive sessions. One core and a memory floor are reserved, never available to lower classes; target input-to-response under 50 ms at full swarm load — the supervisor must never feel the swarm.
2. **P1 — Judge:** test execution, verification, winner selection. The judge outranks the work it judges: a starved judge means unverifiable branches.
3. **P2 — Swarm workers:** fair-queued by remaining budget and progress, so a nearly-finished fork drains before a fresh speculative one consumes.
4. **P3 — Background improvement:** idle-time refactoring, index building, speculation. Runs only on idle capacity, preempted instantly, killed first under pressure.


### 4. Preemption and checkpointing

Agent tasks are long and mostly waiting, so preemption is cheap at the right points. The runtime inserts **cooperative yield points** at every tool call, model call, and mailbox receive. At a yield point a COMPUTE task checkpoints to the store in a target under 10 ms. Involuntary preemption (budget exhaustion, P0 pressure, thermal) forces a checkpoint at the next yield point within a grace window (default 500 ms); a refusing task is killed and resumed from its last yield checkpoint, losing seconds, not its life. Checkpoints are fork-consistent — all of a fork's tasks frozen at one logical instant — the same mechanism behind fork creation, fork kill, and time-travel inspection.

### 5. Build and test caching as an OS service

In a forked swarm the same build and test suite run dozens of times against nearly identical state, so the cache is an OS service, **the Artifact Store**:

- Build inputs (source objects, toolchain ID, flags, environment) are hashed; output is a content-addressed object. Identical inputs anywhere on the machine return the existing artifact in milliseconds instead of recompiling.
- Test results are cached finer: keyed by (test hash, hash of the transitive code it exercises). A fork that changed one module re-runs only tests whose dependency closure intersects its dirty set. The judge re-runs a random sample (default 5%) of cached-pass tests before accepting a merge — the cache accelerates verification but never replaces it.
- Eviction is LRU weighted by recompute cost. Cache contents are versioned objects on the timeline, so "what was already built at time T" is answerable.


### 6. Model calls as an OS service

No agent talks to a model API directly. The **Model Service** alone holds provider credentials and makes the provider calls:

- **Queueing and rate limits:** per-provider token buckets matching real API limits, queued with per-fork fairness — smooth, 429-free throughput instead of every agent discovering the limit and retry-storming it.
- **Routing:** each call declares a requirement class (frontier, fast/cheap, local-only, privacy-mandated). The router maps it to a provider or local model by capability, latency, and remaining fork envelope, and may downgrade a class under envelope pressure — recorded on the timeline, never silently.
- **Dedup:** identical in-flight prompts (same model, same context hash) collapse to one provider call waking multiple mailboxes — forks exploring the same sub-problem hit this constantly.
- **Usage enforcement:** a call is admitted only if the fork's envelope covers its worst-case usage (max tokens). Exhaustion parks the fork's tasks and escalates to the coordinator; a response already in flight is never killed mid-stream.
- **Local vs API:** local inference is scheduled as COMPUTE on the machine's CPU/GPU budget; API calls as MODEL-WAIT. They are substitutable per requirement class, shifting load on-device when the API envelope or network binds, off-device when thermals or compute bind.

### 7. Energy and thermal awareness

This OS runs on one owned machine, not a datacenter, so thermal and power state are scheduling inputs. Sustained temperature above threshold triggers a fixed ladder: kill P3 → reduce P2 CPU refill → prefer API over local inference (heat off the box) — every step logged on the timeline, because a silently throttled benchmark is a lying benchmark. On battery or a watt-hour budget, the same ladder applies. Parked tasks should cost ~0 W.

## Key decisions

1. **Fork, not process, is the accounting and kill unit** — budgets, TTLs, checkpoints attach to forks.
2. **Waiting is classified and accounted** — MODEL-WAIT/HUMAN-WAIT are near-zero-residency scheduler states, not "blocked threads."
3. **Model usage is a kernel-visible resource**, hard-capped per fork *before* the call.
4. **Build/test caching is a shared OS service**, guarded by judge spot-re-verification.
5. **Strict 4-class priority** (human > judge > swarm > background), human capacity reserved.
6. **Cooperative checkpointing at yield points**, kill-and-resume as backstop — the same mechanism powers forks and time-travel.
7. **Winner-takes-all extends to resources** — a losing fork's budget is reclaimed instantly; artifacts survive only as store objects.

## Alternatives considered

- **Stock Linux scheduler + cgroups v2, agents as processes.** Rejected as the native design (retained inside the Linux guest). Cgroups cap CPU/memory but cannot see model spend or park a process at 64 KB. The baseline we must beat, not the design.
- **Pure actor runtime (Erlang/BEAM-style) as the whole scheduler.** BEAM's cheap mailboxes, reduction-counted preemption, and supervision trees are the closest existing model to agent tasks; we borrow all three. Rejected wholesale: BEAM has no notion of forked system state, content-addressed artifacts, or API spend.
- **Serverless execution (snapshot/restore, Firecracker-class).** Borrowed heavily — snapshot resume is our checkpoint mechanism — but rejected as the top-level model: serverless assumes stateless, short, independent invocations; agent tasks are stateful, long, and fork-related. Its economics invert here: "cold" is our *normal* state, so resume must be the fast path.
- **One global scheduler queue, and trusting agents to self-declare class/budget.** Both rejected: fork-local queues (work-stealing only within P2) make budget enforcement and kill isolation natural, and a buggy agent would declare everything COMPUTE and urgent — so classes are runtime-assigned from observed behavior (issuing a model call *makes* a task MODEL-WAIT) and budgets are set by the fork's spawner, never the fork itself.

## How we prove it's better (metrics)

Same swarm workload, same hardware, Linux baseline (current distro, process-per-agent). Keep/kill targets, not aspirations:

| Metric | Method | Target |
| --- | --- | --- |
| Cost of parked agents | Park 100 / 1,000 / 10,000 MODEL-WAIT tasks; measure memory, CPU, power | ≤ 64 KB, ~0% CPU per task; 10,000 parked ≤ 650 MB (baseline: 50–500 GB — infeasible, which is the point) |
| Fork creation under load | Fork while 20 forks run a mixed swarm | p95 ≤ 100 ms to first task, ≤ 2× idle fork time |
| Wake latency | Response completes → task executes | p95 ≤ 10 ms, excluding network |
| Cache hit value | 10-fork swarm, one codebase, 1 hour | ≥ 70% of build/test seconds cache-served; spot-check failures: 0 tolerated |
| Judge throughput | Tasks verified/hour, fixed hardware | ≥ 3× baseline |
| Human responsiveness | P0 latency at max P2/P3 load | p95 ≤ 50 ms, zero starvation |
| Usage control | Deliberately runaway fork | Usage halts at envelope ±0%; zero calls after kill |
| Thermal honesty | Max load, 1 hour | Every derate a timeline event; parked ≈ 0 W |

## Risks

- **This is the least-proven layer of the OS.** Forkable state has partial precedents; a wait-class-aware scheduler with usage as a resource has none at OS level. Mitigation: every mechanism degrades gracefully — parked tasks to suspended processes, fork budgets to cgroup caps, the Model Service to a proxy — so a boring version can ship and tighten.
- **Misclassification and gaming.** Wrong wait-classes collapse fairness; a wrong "cache-safe" or "needs the frontier model" judgment errs in the expensive direction. Classifiers will be wrong sometimes.
- **Checkpoint semantics for external state.** A task checkpointed after sending a network request or half-streaming a response cannot be naively resumed. Tasks with irreversible side effects need idempotency contracts, and some will violate them.
- **The judge's 5% spot-check is a security parameter disguised as a performance one.** A poisoned cache or wrong test selection can pass bad code at 5%; raising the rate costs the throughput that justifies the cache.
- **Single-machine thermals cap the headline number.** "100 parallel agents" is easy when 90 are parked; 100 simultaneously *computing* agents on consumer hardware is a space heater with a scheduler. Publish capacity honestly per hardware tier. The Model Service is also a single point of failure: if it dies, every agent waits; if its routing is wrong, every fork overspends the same way simultaneously.

## Open questions

1. What is the real wait-class distribution? The 60–90% model-wait figure is an estimate; the first prototype must instrument a real swarm and publish the true breakdown before parked-state targets are finalized.
2. Budgets in tokens or abstract credits? Tokens are honest but provider behaviour shifts under a running fork; credits are stable but hide real consumption.
3. When a fork loses, what happens to its in-flight, already-paid model calls — harvested into the winner, discarded, or charged to both?
4. Should the judge's spot-check rate be adaptive — rising when changes touch capability-escalating or judge-adjacent code?
5. Where does local inference sit when the GPU also drives the supervisor's display — P2, or its own class with display preemption rights?
6. What is the minimum viable version that still beats Linux measurably, and should that be Phase 1?
