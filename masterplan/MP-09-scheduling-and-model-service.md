# MP-09 — Scheduling & the Model Service

> Decides doc 11's open questions. Authority: doc 00 wins; doc 19's G1 ruling and doc 05's fork budgets stand as amended. The 60–90% model-wait figure in doc 11 is **an unverified estimate** throughout this document — never a premise. No currency figures anywhere; units are tokens, ms, requests/min, watts.

## 0. Summary of decisions

| # | Question | Decision |
|---|---|---|
| 1 | Real wait-class distribution | Instrument first, publish, then finalise parked targets. Spec in §1. |
| 2 | Tokens vs credits | **Dual ledger:** native provider tokens are the enforcement unit; a normalised credit is a *reporting* unit only, computed from them. |
| 3 | Losing fork's in-flight calls | **Cancel at the fork-kill barrier where the provider allows it; harvest the partial stream into the store as an untrusted artifact; charge actual usage to the losing fork, never double-charge the winner.** |
| 4 | Adaptive judge spot-checks | **Yes — risk-tiered:** 100% / 25% / 5% by change class, with a floor, a random component in every tier, and automatic escalation on any hit. |
| 5 | Local inference class | GPU: **G1** (doc 19, settled). CPU-side: a new sub-class **P1.5 Model-Local**, between Judge and Swarm, preemptible at token boundaries, never in P0's reserved capacity. Routing policy in §5. |
| 6 | Minimum viable version (doc 11 Q6) | The Phase 1 coordinator + Model Service proxy + instrumentation (§1, §7) on stock Linux **is** the MVP and belongs in Phase 1. |

---

## 1. Q1 — The measurement plan: instrument, don't assume

### Evidence

The only large public trace of real coding-agent work is **TraceLab** (Univ. of Washington SyFI): ~4,300 sessions, ~350,000 LLM steps, ~430,000 tool calls, 43 developers, ~8 months, across Claude Code and Codex and 20+ model versions. Its numbers are the best prior we have — and they do **not** support a single model-wait share. Per request: mean 8.8 LLM–tool cycles, 10.8 tool calls; a single LLM generation averages ~13 s and a tool call ~18 s; median end-to-end request ~38 s, mean ~4 min, p99 ~44 min; tool calls >1 min are only 4% of calls but **85% of total tool-call time**; the gap *between* requests (human reading/typing) averages 46.7 min against a 1.4 min median. Inputs outnumber outputs 294× (52.56 B cached input tokens vs 186.9 M output tokens). (https://syfi.cs.washington.edu/blog/2026-06-25-tracelab/ ; paper: https://arxiv.org/pdf/2606.30560) A second characterisation of ReAct agents across five benchmarks finds decode dominating 91.0–98.6% of *LLM* time once prefix caching is effective (cache-hit ratios 84.6–99.5%), and tool behaviour shifting from read/explore early to execute/write late — i.e. the wait mix changes *within* a task, not just between tasks. (https://borowiecki.dev/pdf/2605.26297v1)

Two lessons: (a) any distribution quoted without stating its denominator (per-step? per-request? including inter-request human time?) is meaningless — TraceLab's own figures flip depending on whether human gap time is in the frame; (b) heavy tails dominate: means mislead, so the plan must publish percentiles and class shares *of wall-clock*, with the tail classes (long tool calls) separated.

**Telemetry standard.** OpenTelemetry's GenAI semantic conventions define exactly the span taxonomy needed — `gen_ai.operation.name` ∈ {`chat`, `execute_tool`, `invoke_agent`, `plan`, …}, with `gen_ai.request.model`, `gen_ai.usage.input_tokens`/`output_tokens` — but as of Dec 2026 **every `gen_ai.*` item is at Development stability**, the conventions moved to their own repo (`open-telemetry/semantic-conventions-genai`, first standalone release v0.1.0, 21 Nov 2026) with breaking changes. (http://dev.to/shubhampalriwala/opentelemetry-genai-semantic-conventions-what-they-cover-their-status-in-2026-and-which-tools-4nhk ; https://agentsfordevs.com/guides/llm-observability) So: adopt the *names*, pin the version, and treat our own event schema (§7.3) as the stable internal contract, with an OTel exporter as an adapter — never the reverse.

### Decision — the instrumentation spec

**Where.** Two layers, both mandatory before any parked-state target is finalised:

1. **Harness layer (jcode/OpenCode-class, Phase 0/1, stock Linux).** A wrapper/shim around the builder's session loop that emits one event per state transition (§7.3). In a jcode-class harness this means instrumenting: session start/end, every model request dispatch and first-token/complete receipt, every tool-call dispatch and return, every human prompt/approval boundary. No sampling at this layer in Phase 1 — volumes are small and the tail is the point.
2. **Coordinator layer (Phase 1).** The coordinator stamps each event with `fork_id`, `intent_id`, `node_id` and its own monotonic clock, and records scheduler-side events the harness cannot see: queue wait in the Model Service, rate-limit holds, park/wake, checkpoint, judge queue/run.

**Separation rule (the taxonomy's core).** A task's wall-clock is partitioned by *what would unblock it*, assigned by the runtime at the blocking call, never self-declared (doc 11 already requires this):

| Wait-class | Entry condition | Exit condition | Clock stops at |
|---|---|---|---|
| `COMPUTE` | Task runnable / running on CPU (incl. local inference decode, §5) | It blocks or yields | Next blocking call |
| `BUILD-TEST` | Child process is a declared build/test command (coordinator's command classifier) | Child exits | Exit + result read |
| `TOOL-EXEC` | Any other tool/child/network call returns a handle | Result delivered to task mailbox | Mailbox post |
| `MODEL-WAIT-QUEUE` | Model Service accepts request, not yet dispatched (rate-limit/fairness hold) | Dispatch to provider/local engine | Dispatch timestamp |
| `MODEL-WAIT-INFER` | Dispatched; awaiting first token or completion | Stream complete / error / cancel | Terminal event |
| `HUMAN-WAIT` | Approval, prompt, or takeover pause requested | Human action event, or timeout | Action timestamp |
| `PARKED` | Working set released while in MODEL-WAIT or HUMAN-WAIT | Wake enqueued | Resume start |
| `JUDGE-WAIT` | Fork submitted, judge not yet running it | Judge starts / verdict posted | Verdict post |

Doc 11's four classes survive, but MODEL-WAIT is split into QUEUE vs INFER (they have opposite fixes: queue = fairness/limits, infer = provider latency) and BUILD-TEST is split out of COMPUTE/TOOL-EXEC, because TraceLab shows long tool calls are the tail risk and doc 11's own "5–20% builds/tests" estimate is exactly what must be tested, not folded into a bucket where it can hide.

**Sampling & sufficiency.** Phase 1: 100% event capture, content-free (no prompts/outputs in the trace; hashes only — TraceLab's sanitiser stage is the precedent). A distribution is *defensible* when: ≥300 completed tasks **and** ≥100 swarm-hours **and** the 95% confidence interval on the MODEL-WAIT share (task-level bootstrap, tasks not steps as the unit — steps within a task are correlated) is ≤ ±5 percentage points, **and** the collection spans ≥3 distinct intent types and both resolution modes (doc 05). If the CI has not closed at 300 tasks, keep collecting; do not publish a point estimate. Publish: per-class share of wall-clock (median task + aggregate, both — they differ under heavy tails), p50/p90/p99 dwell per class, transition matrix, and the full anonymised trace set, versioned like the scoreboard.

**Confidence: High** that this plan yields a defensible distribution; **Low** on any prior for what it will find. **Falsifier:** if, at 300 tasks, between-intent variance in MODEL-WAIT share exceeds 40 points, no single distribution exists — doc 11's parked targets must then be set per intent class, and the "typical swarm task" framing is dropped.

---

## 2. Q2 — Budgets: tokens or abstract credits?

### Evidence

Tokens are not a unit. The same 17-word sentence counts 26 tokens (GPT-4o), 24 (Claude), 27 (Gemini) (https://theneuralbase.com/litellm/learn/beginner/token-counting-differences-across-providers/); a prompt counted at 1,200 tokens on one provider can reach 1,800 on another after migration, because tokenizers differ structurally — OpenAI tiktoken BPE (`cl100k_base`/`o200k_base`), Anthropic's proprietary BPE (countable exactly only via its `count_tokens` API), Google's SentencePiece unigram (via `countTokens`), Llama's HF tokenizer. (https://www.n4n.ai/blog/comparing-tokenizers-when-migrating-between-llm-providers/) The production multi-provider abstraction, LiteLLM, embodies the consequence: exact counting requires *provider-specific* counting APIs per provider, local tiktoken is only a fallback, and its proxy now **returns an error rather than a local estimate** when the provider count is unavailable, because estimates diverged badly. (https://docs.litellm.ai/docs/count_tokens) Providers also *account* differently on the same tokens: OpenAI charges rate-limit usage as max(`max_tokens`, estimated prompt tokens) up front, while Anthropic counts output tokens only as generated and excludes cache-read input tokens from ITPM. (https://llmopsguide.com/articles/llm-rate-limiting)

So a single "token" budget silently changes size when the router changes provider — exactly the failure doc 11's question worries about — while a pure credit hides the one quantity the provider actually enforces and bills against.

### Decision — dual ledger

- **Enforcement ledger (authoritative): native tokens, per provider+model**, as a triple `(input_uncached, input_cached, output)` — the split is mandatory because providers treat the three differently for both limits and accounting. Admission control (doc 11 §6) checks the fork's envelope in the *target provider's* tokens, using that provider's counter (API count where one exists; local tokenizer otherwise; never a cross-provider estimate — on counter failure, admit against a conservative over-estimate and flag the call).
- **Reporting ledger (derived): one credit = 1,000 tokens of a named reference tokenizer** (the local model's tokenizer, since it is fully local and version-pinned), computed *from* the native counts for the supervisor's daily ledger and cross-provider comparisons. Credits never gate a call; if credits and native tokens disagree, native wins and the discrepancy is logged.
- Envelopes are set in native tokens per requirement class (doc 11 §6); the coordinator translates an intent-level credit ceiling into per-class native envelopes at decomposition time, with the translation table versioned on the timeline.

**Confidence: High.** **Falsifier:** if a provider ships a stable, exact, local counter for all routed models and routing converges to that single provider for a full quarter, the dual ledger is overhead — collapse to native only, by a judged change.

---

## 3. Q3 — The losing fork's in-flight model calls

### Evidence

Serving practice is unambiguous that cancellation is a throughput feature, not politeness: an engine that keeps decoding for a departed client holds a batch slot and KV blocks a live request is queued for; in a controlled agent-serving exercise, honouring cancellation dropped engine steps from 58 to 44 (≈24%) with a third of requests abandoned, and abort is nearly free in a paged engine because it is the same bookkeeping as preemption. (https://snowch.github.io/llm-serving-from-scratch/ch24-agents-and-tool-use/) Cost-aware speculative-execution work for LLM agents adds the accounting rule: speculation is admissible only for side-effect-free/stageable steps, wrong speculation is rolled back by re-execution, and the method specifies *mid-stream cancellation with fractional-waste accounting* — you pay for tokens actually generated, and the waste is charged to the speculation that caused it. (https://arxiv.org/html/2606.07846) Provider streaming APIs support client disconnect/abort; tokens already generated are already incurred — no provider refunds completed generation.

Doc 05 already decides the surrounding facts: forks never perform irreversible external effects, and doc 11 §6 says "a response already in flight is never killed mid-stream" — that clause protects *budget enforcement* from corrupting accounting, but read literally it conflicts with winner-takes-all kill semantics and wastes the exact resource §2 meters.

### Decision — cancel, harvest, charge once

1. **Cancel at the kill barrier.** When a fork loses / is killed, the Model Service issues a provider abort for each of its in-flight calls at the next token boundary. This **amends doc 11 §6's "never killed mid-stream"**: that clause now applies only to *budget-exhaustion within a live fork* (finish the stream, then park), not to fork death. Recorded here as a proposed amendment for ratification.
2. **Harvest the partial.** The partial stream (tokens generated up to abort) is written to the content-addressed store as an artifact of the losing fork — minable under doc 05's "good ideas in losers are re-applied deliberately," never auto-injected into the winner (it is unjudged, possibly mid-sentence output; the winner's coordinator may *request* it like any archived artifact).
3. **Charge once, to the loser.** Actual usage (input in full, output up to abort) is charged to the losing fork's ledger and rolled into the intent's total cost — the intent bought the race, so the intent's cost-per-shipped-change (doc 05) includes its losers. The winner is never charged for a call it did not make; no call is charged twice. Local-engine calls charge the loser's compute envelope for GPU/CPU time actually consumed.

**Confidence: High** on cancel+charge-once; **Medium** on harvest value (partials may rarely be worth mining — keep them anyway; storage is the cheap part and doc 05's archive rule already pays it). **Falsifier:** if provider aborts in practice fail to stop generation/billing in >10% of audited kills, revert to finish-the-stream for API calls and keep cancel for local only.

---

## 4. Q4 — Adaptive judge spot-check rate

### Evidence

Flat-rate sampling is what you do when you have no risk signal; CI at scale stopped doing that. Google's pre-submit regression selection catches regressions for 40% of failing commits on a budget of 0.9% of total execution cost by ranking with call-graph features (https://storage.googleapis.com/gweb-research2023-media/pubtools/1048985.pdf); its speculative post-submit cycles, driven by a transition-prediction model, cut median time-to-detect a novel breakage from 107 to 37 min (≈65%) by running *predicted-likely-failing* tests more often (https://prx.oniket.workers.dev/:443/https/hackthology.com/pdfs/icst-2025.pdf). Meta's predictive test selection is reported to find >99.9% of regressions while running ~⅓ of tests. (https://testomat.io/blog/predictive-test-analytics/) The common structure: selection probability is a function of *change-to-test risk* (recent failure rate is the single strongest feature; change-touching and churn add signal), and a full run still happens on a cadence — prediction *prioritises*, it does not exempt. Risk-aware selection research (MOX, on ABB industrial CI data) retains 96.7–98.2% of recorded failures at 54–58% of full-suite cost. (https://www.mdpi.com/2079-9292/15/17/3854)

Doc 11's spot-check is a different animal from test *selection* — it re-runs cached-pass tests to catch a poisoned/wrong cache — but the risk logic transfers: the cost of a missed bad pass is not uniform. A cached pass on a capability checker or judge-adjacent code is a security event; on a leaf UI module it is a bug.

### Decision — three tiers, floor + randomness + escalation

| Tier | Change class (assigned by the judge's permission checker, not the worker) | Spot-check rate |
|---|---|---|
| T0 | Touches judge, capability manager, scheduler, Model Service, permission rules, or any capability-escalating surface | **100%** — cache never trusted; full re-run |
| T1 | Touches shared libraries, store, fork engine, or files with a failure in the last 30 days | **25%** |
| T2 | Everything else | **5%** (doc 11's default, retained as the floor tier) |

Rules: every tier's sample is **random**, not worker- or cache-suggested; any spot-check failure **escalates the whole fork to 100% re-run and raises that change class one tier for 30 days**; rates are re-derived monthly from observed cache-error rates per tier (target: expected missed-bad-pass rate <0.1% per merge, computed from the tier's measured cache-error base rate); the nightly/full judge run (doc 05 cadence) is unaffected — spot-checks guard the cache, they do not replace judging.

**Confidence: Medium-High.** The tiering logic is well-precedented; the exact rates are starting values that the escalation data must tune. **Falsifier:** a single T2 spot-check failure traced to cache poisoning (rather than flakiness) invalidates the 5% floor — T2 rises to 15% and the cache's trust model is re-reviewed before any merge relies on it again.

---

## 5. Q5 — Local inference: CPU-side class and the local/API routing policy

Doc 19 already settles the GPU side: local inference is **G1**, below G0 display with absolute display preemption at frame boundaries, bandwidth-capped. What remains is the CPU scheduler's view and the router.

### Evidence

**Throughput on APU-class hardware spans an order of magnitude by generation, which is why doc 19's "name the machine" rule matters.** Older Vega-class APUs: llama.cpp on a Ryzen 5 5600G gives 7B Q4 generation at ~6 tok/s CPU, ~11–13 tok/s with Vulkan iGPU offload, prefill 42–78 tok/s. (https://specpicks.com/reviews/ryzen-5-5600g-igpu-local-llm-inference-2026) Current RDNA-class APUs (Ryzen AI Max+ 395 / Radeon 8060S, the doc-19 reference class): Llama 2 7B Q4_0 at **49–54 tok/s generation, 685–1,704 tok/s prompt processing** (ROCm/Vulkan, llama-bench), and MoE models far higher per active parameter. (https://rigbench.pages.dev/gpu/amd-ryzen-ai-maxplus-395-radeon-8060s/ ; https://datarootlabs.com/benchmarks/hardware/amd-ryzen-ai-max-plus-395) Compare TraceLab's API decode: median ~41 tok/s normalised (Claude 46.8, Codex 33.9) with ~3.1 s TTFT per step. So on the reference APU a *small local model is decode-competitive with API calls and has no network TTFT*, while a frontier model is not locally available at any speed. Local is a latency/privacy/offline tool for the fast/cheap class, not a frontier substitute.

**Serving mechanics that transfer from vLLM — and those that don't.** vLLM's gains come from PagedAttention (KV-cache waste 60–80% → <4%; 2–4× throughput vs FasterTransformer/Orca at equal latency, on A100s) and continuous (iteration-level) batching. (https://www.internalsdecoded.com/articles/batching-and-pagedattention ; paper: Kwon et al., SOSP 2023, arXiv:2309.06180) On a single machine serving *its own* swarm: **continuous batching transfers directly** (the swarm is a natural batch — many forks awaiting decode — and iteration-level admission is what lets G1 preempt at token boundaries for G0); **chunked prefill transfers** (long agent contexts — TraceLab median ~119K prefix tokens — must not head-of-line block decode or the display path's CPU side); **PagedAttention's block-table KV management transfers as a design** (it is also what makes abort cheap, §3, and prefix sharing across forks of one task — TraceLab's 95.7% global prefix-cache hit rate is the workload argument) — but its *headline multipliers do not transfer*: they were measured against datacenter baselines at high concurrency on discrete GPUs; on a unified-memory APU the binding constraint is memory bandwidth shared with G0 (doc 19), not KV fragmentation, so expect the win as *latency stability under mixed load*, not 2–4×.

### Decision

- **CPU-side class: P1.5 `MODEL-LOCAL`** — a distinct class between P1 Judge and P2 Swarm. Rationale: local inference *is* the judge's and coordinator's potential dependency (a starved local model stalls P1 work that routes to it), but it must never touch P0's reserved core/memory floor, and unlike P1 it is preemptible at token boundaries without correctness loss. Its CPU work (tokenisation, sampling, tool-loop) is charged to the *requesting fork's* CPU bucket; its GPU work is charged under G1.
- **Routing policy (Model Service, per call, in order):** (1) `privacy-mandated` / `local-only` class → local, queue if G1 is saturated, never spill to API. (2) `frontier` class → API always (no local model qualifies; do not pretend otherwise). (3) `fast/cheap` class → local if predicted local completion (queue + prefill + decode at measured tok/s for that model) beats the API's recent p50 for the same class **and** the thermal envelope (doc 19 §5) has headroom; else API. (4) Under API rate-limit pressure (§6) or network loss, `fast/cheap` and degradable `frontier` calls spill *to* local, recorded on the timeline as a downgrade per doc 11 §6 — never silently. (5) A fork's first call of a session defaults to whichever route is warm (local model loaded / API connection pooled); cold-starting the local engine to save a network round-trip is a measured decision, not a default.

**Confidence: Medium-High** (class placement is a design judgement; throughput figures are measured but generation-dependent). **Falsifier:** if, on the frozen reference target, local `fast/cheap` p50 completion under mixed G0+G2 load is worse than API p50 for 2 consecutive measurement weeks, the default in rule (3) flips to API-first and local becomes privacy/offline-only.

---

## 6. Provider rate limits — the Model Service as the only client

### Evidence

Providers enforce **multi-dimensional token buckets**: OpenAI — RPM/RPD/TPM/TPD per organisation+project+model, reported via `x-ratelimit-limit/remaining/reset-{requests,tokens}` headers with `Retry-After` on 429; Anthropic — RPM + separate ITPM/OTPM per model class, explicitly a **token bucket** (continuous refill, not minute-boundary reset), reported via `anthropic-ratelimit-*-remaining/-reset` (RFC 3339), cache-read input tokens excluded from ITPM; Gemini — RPM/input-TPM/RPD per project. (https://infro.io/blog/llm-rate-limits-429-handling ; https://aiengineeringreview.com/articles/rate-limiting-llm-apis) The accounting asymmetries of §2 (OpenAI's max(`max_tokens`, estimate) up-front charge vs Anthropic's as-generated output counting) mean a naive per-fork fair queue can still 429: admission must reserve against the *provider's* counting rule, not ours.

### Decision

The Model Service maintains, per (provider, model-class): one token bucket per enforced dimension (requests, input tokens, output tokens), refilled at the provider's published limit, **continuously reconciled from response headers** (remaining/reset values overwrite local estimates — headers are ground truth; local counting is only for between-response prediction). Admission reserves max(`max_tokens`, counted input) for OpenAI-style accounting and counted-input + reserved output separately for Anthropic-style. On 429: the *service* (never the fork) honours `retry-after`, the request returns to the head of its fairness class, and the event is a `MODEL-WAIT-QUEUE` dwell (§1) plus a timeline event — a 429 reaching a fork is a Model Service bug by definition. Fairness within a provider bucket is weighted round-robin by fork priority class (P1 judge/coordinator traffic has its own reserved sub-bucket, 20% of each dimension, non-borrowable downward, borrowable upward when idle).

---

## 7. Concrete spec

### 7.1 Parked state and the ≤64 KB claim — plausibility check

The claim is plausible **only because a parked record is a continuation, not a process snapshot** — and the precedents show why the distinction matters. Snapshot/restore systems pay in proportion to state: Firecracker boots in ~125 ms with <5 MiB VMM overhead and restores snapshots by CoW mmap in the tens-of-ms range (https://github.com/cloudfoundry/agentic-runtime-notes/blob/HEAD/research/firecracker-microvm.md); Lambda SnapStart restores Firecracker snapshots in ~180–400 ms in measured tests (vs 1.4–8.5 s cold init) by chunking snapshots into 512 KB blocks with tiered caching (https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency/ ; measurements: https://harun.dev/blog/lambda-snapstart-terraform-cold-starts); CRIU restoring a ~266 MB process image takes ~43–143 ms in benchmarks, and seconds at GB scale (https://github.com/checkpoint-restore/criu/pull/2895); Wasm/Wizer snapshotting reduces restore to instantiating from pre-initialised memory — µs–ms class, per-instance memory KB–low-MB (https://www.webassembly-wasm.com/webassembly-core-concepts-browser-runtime/module-caching-and-startup-performance/snapshotting-initialized-wasm-with-wizer/).

So: a 64 KB *record* (IDs, capability set, wake condition, resume token, mailbox pointer — doc 11 §1's own list) is comfortably sized; 10,000 × 64 KB = 640 MB matches doc 11's target. But **wake cost is not in the 64 KB**: resuming means re-materialising the working set from the content-addressed store (CoW — only dirty pages are read, the SnapStart/Firecracker lesson) or restarting the service from its ServiceDef (doc 20's fork-at-rest v1). The scoreboard must therefore publish *wake latency vs working-set size* alongside the residency figure, or the 64 KB number becomes marketing. Verdict: **claim stands, scoped to the record; wake is budgeted separately** (target: p95 wake ≤10 ms for record+mailbox check, working-set re-materialisation reported as its own distribution).

### 7.2 Model Service API (internal, typed, sole credential holder)

```
Submit(req) -> call_id
  req: { fork_id, node_id, requirement_class: frontier|fast|local-only|privacy,
         messages_ref (store hash), tools_ref?, max_output_tokens,
         idempotency_key, deadline_ms, stream: bool }
  -> admission: ACCEPTED | QUEUED(position, est_dispatch_ms) | REJECTED_ENVELOPE
Cancel(call_id, reason: fork_killed|superseded|deadline) -> {tokens_in, tokens_out_actual}
Status(call_id) -> queued|dispatched|streaming|done|error|rate_limited(retry_after_ms)
Result(call_id) -> mailbox post: { output_ref, usage_native{provider, model,
                   in_uncached, in_cached, out}, usage_credits, route: api|local,
                   downgrade?: {from_class, reason} }
Budget(fork_id) -> { envelopes per class (native tokens), consumed, reserved_inflight }
RouteTable() -> per class: current route, measured p50/p95 completion, bucket levels
```
Invariants: no other component holds provider credentials; every call carries `fork_id` (no unattributed spend exists); identical in-flight `(model, context_hash)` dedups to one provider call with multiple mailbox wakeups (doc 11 §6); every routing downgrade and every 429 is a timeline event.

### 7.3 Instrumentation event schema (one JSON object per transition)

```json
{ "v": 1, "ts_mono_ns": 0, "ts_wall": "RFC3339",
  "trace_id": "intent", "task_id": "", "fork_id": "", "node_id": "",
  "event": "state_enter|state_exit|model_dispatch|model_first_token|
            model_complete|tool_dispatch|tool_return|park|wake|
            checkpoint|judge_submit|judge_verdict|human_request|human_action",
  "wait_class": "COMPUTE|BUILD-TEST|TOOL-EXEC|MODEL-WAIT-QUEUE|
                 MODEL-WAIT-INFER|HUMAN-WAIT|PARKED|JUDGE-WAIT",
  "model": "", "provider": "", "route": "api|local",
  "tokens": {"in_uncached":0,"in_cached":0,"out":0},
  "tool": "", "detail_hash": "sha256 of content, content itself never stored" }
```
Derived, published per §1: class dwell distributions, transition matrix, per-intent cost ledger join (tokens ↔ wall-clock ↔ verdict).

---

## 8. What this changes elsewhere

Doc 11 §6's "never killed mid-stream" is narrowed (§3 — ratification needed). Doc 11's metrics table gains two rows: *wake latency vs working-set size* (§7.1) and *wait-class distribution, measured* (§1) as the gate for finalising the parked targets. Doc 20's Phase 1 spec gains the §1 instrumentation and §7.2 proxy as named Phase 1 components — they are the MVP of this whole proposal (doc 11 Q6): a coordinator that can measure itself and meter its model spend beats Linux measurably before any native scheduler exists, and every later phase inherits its traces.

*Word count ≈ 3,900 (incl. tables/schema).*
