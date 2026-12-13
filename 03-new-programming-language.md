# 03 — A New AI-Native Programming Language: Should We Build One, and What Would It Be?

> **Status:** Gated — parked by its own gate until after the Phase 3 decision. Do not build from this yet.

Yes — but not first, and not as a vanity project. This proposal designs a new language, provisionally **Lattice**, whose reason to exist is that its primary author is an AI agent and its primary reader-who-must-trust-it is a human supervisor: every program totally machine-checkable, every error teaching the agent how to fix itself, every permission visible in the type of the code that uses it, and every version of code and data forking, diffing, and rolling back together as one object in the OS's typed state graph. Rust is the correct language to build the OS in on day one — safe, fast, and models already write it well — but Rust was designed for human teams in 2010, and its friction points for agents (opaque macros, lifetime puzzles with prose errors, permissions enforced socially rather than in types, diffs as line noise) are exactly what an AI-native OS cannot afford at scale. Lattice is therefore specified now, prototyped in parallel, and adopted component-by-component only when it beats Rust on a frozen, measured task set — the same replacement rule the wider plan applies to every component.

## Proposal

Design Lattice as a small, deliberately boring-looking language with radical guarantees underneath:

1. **Total machine-checkability.** A Lattice program is a typed graph that text serialises to — not text a compiler interprets. Parsing is unambiguous (one syntax, no macros, no preprocessor, no operator overloading), formatting is canonical, and every declaration carries a stable content hash. Two agents editing the same module produce graphs the OS diffs node-by-node, not line-by-line.
2. **Errors that teach.** Every diagnostic is a structured object, not a paragraph: `{code, expected, found, minimal_fix, counterexample}`. A failed type check must produce the smallest concrete value demonstrating the failure. The agent receives a repair it can apply or refute, never a riddle.
3. **Capabilities and effects in the type signature.** A function declares what it may do — `net`, `fs.read(path)`, `state.write`, `time`, `spawn` — in its header, compiler-checked and runtime-enforced. Code without `net` *cannot* open a socket, whatever a dependency tries. The supervisor sees a component's entire power from its signature alone.
4. **Determinism by default.** No ambient randomness, wall-clock, environment, or global mutable state. Non-determinism is an explicit effect with a recorded input, so builds and test runs replay bit-for-bit and a system fork replays identically.
5. **Code and data version together.** Types are versioned objects in the state graph; changing one creates a new version plus an explicit, checked migration. A fork of the OS forks code, data, and migrations atomically — no "the binary updated but the database didn't."
6. **Human readability is a hard constraint.** The supervisor approves capabilities and reviews diffs, so syntax optimises for a tired human on a phone: short lines, no sigil soup, names over symbols, semantic diffs rendered as "added a network call to `sync`" rather than 40 changed lines.

Adoption is staged (detailed under Key decisions): Rust builds the kernel interfaces, runtime, and Lattice compiler itself; Lattice first targets leaf components — tools, services, policies — and earns promotion only by measurement.

## Language sketch

**Sketch 1 — a network call, with permission visible.** Rust today — the permission is nowhere in the code; any dependency can do the same:

```rust
use std::net::TcpStream;
use std::io::{Read, Write};

fn fetch_status(host: &str) -> std::io::Result<String> {
    let mut s = TcpStream::connect(format!("{host}:443"))?;
    s.write_all(b"GET /status HTTP/1.0\r\n\r\n")?;
    let mut buf = String::new();
    s.read_to_string(&mut buf)?;
    Ok(buf)
}
```

Lattice — the capability is in the header, the failure modes are named, and the compiler will reject any call inside the body that exceeds `net.connect`:

```lattice
fn fetch_status(host: Host) -> String
  needs net.connect(host, 443)
  fails Offline | Refused | Timeout(after: 5s)
{
  let s = net.connect(host, 443, timeout: 5s)
  s.send("GET /status")
  return s.read_all()
}
```

If an agent later edits the body to also write a file, compilation fails naming the missing `fs.write` capability — the supervisor sees the power change in the signature diff, without auditing the body.

**Sketch 2 — trying two implementations and letting the judge pick.** The OS's core loop (fork, test, winner-takes-all) as language, not orchestration scripts. In Rust this is threads, channels, `Arc<Mutex<_>>`, and a hand-rolled harness. In Lattice:

```lattice
task improve_latency(cache: Cache) -> Cache
  needs state.fork, state.commit
  proves p99_lookup < 2ms, hit_rate >= before.hit_rate
{
  attempt a { cache.with_index(hash_index) }
  attempt b { cache.with_index(tree_index) }
  // both run on forks; the runtime keeps the first attempt
  // satisfying `proves`, discards the other, records both proofs
}
```

The `proves` clause is not a comment: the runtime refuses to commit a failing attempt, and the discarded attempt stays on the timeline with its failing measurement attached.

**Sketch 3 — evolving a type without breaking its data.** Rust scatters manual `serde` migrations across the codebase; Lattice makes migration part of the type:

```lattice
type Session @3 {
  user: UserId
  device: DeviceId
  caps: Set<Capability>
  from @2 { user, device } => {
    caps := default_caps(device)   // checked: total, deterministic
  }
}
```

Old data upgrades via a checked, total function — and since the migration is in the graph, a fork can run `@3` while mainline runs `@2`, with no flag day.

## Key decisions

- **Name and scope:** *Lattice* (provisional). Systems-capable, GC-optional: region-based memory for kernel-adjacent components, managed memory only in leaf services. Two explicitly-marked tiers, never a silent runtime cost.
- **No macros, no metaprogramming in v1.** They are the single largest source of un-diffable, un-checkable code in Rust and C. Code generation happens through checked functions over typed graphs, or not at all.
- **Compiler is the first judge.** Lattice compiles to a verified intermediate form the runtime re-checks at load time, so a buggy or compromised compiler cannot smuggle in a capability the signature doesn't declare.
- **Interop before purity.** Lattice components link against Rust through a capability-typed FFI: a Rust function is callable only through a declared Lattice signature stating its effects, which the runtime wraps and enforces. The Rust ecosystem stays reachable without being trusted.
- **Staged adoption, gated by measurement (the Phase 4 idea, made explicit):**
  - *Stage 0 (now):* Rust for everything. Lattice exists as a spec plus a reference interpreter for the three sketches above.
  - *Stage 1:* Lattice for new leaf components — CLI tools, policy rules, supervisor-facing services — where its runtime cost is irrelevant and its signature-auditing pays immediately.
  - *Stage 2:* Lattice for new mid-tier services, only after it beats Rust on the frozen task set (below).
  - *Stage 3:* Lattice may rewrite a Rust component only under the plan's replacement rule: passes the original's tests, beats it on a benchmark, fully reversible. The kernel stays Rust unless Stage 3 evidence says otherwise — which may be never, an acceptable outcome.

## Alternatives considered

- **Rust for everything, forever.** The strongest alternative, and the default if Lattice never proves itself. It gives up capability-in-types (Rust has no effect system), structured self-repairing errors, first-class code+data versioning, and semantic diffing. We would end up bolting all four onto Rust with tooling — designing a language anyway, badly, in the gaps.
- **Extend Rust / a Rust dialect (custom lints, macros, proc-macro "effects").** Rejected: inherits Rust's ambiguity and macro opacity, produces code that is neither valid Rust nor checkable Lattice, and fragments the training-data advantage that makes Rust attractive.
- **An existing research language (Lean, Dafny, Koka, Austral).** Each gets one property brilliantly — verification, effects, capabilities — none gets the combination (systems performance, deterministic builds, agent-oriented diagnostics, OS-state integration). Austral's capability model and Koka's effect rows should be mined, not adopted wholesale.
- **A visual / no-code graph language.** Rejected as the primary form: the supervisor must read code on a phone and agents must generate it from text models. A graph *underneath* with a textual *surface* gets both; visual-only gets neither.
- **Letting each swarm invent its own DSL per component.** Rejected outright: it destroys cross-component checkability, the property the whole OS is built on.

## How we prove it's better

"Better" is a scoreboard, frozen before Stage 1, run identically against Rust and Lattice implementations of the same components. Lattice is adopted only where it wins, and the results are published in the repo either way:

- **Agent task success rate:** on a frozen set of ≥50 representative component tasks (write, modify, repair), the fraction the same agent model completes with zero human intervention. Target: Lattice ≥ Rust + 15 percentage points by Stage 2.
- **Repair loops per task:** median compiler-error → fix cycles before a passing build — where structured errors must pay. Target: ≥30% fewer cycles than Rust.
- **Reviewability:** a supervisor shown only a semantic diff correctly states what a change does and what new powers it grants, timed. Target: ≥2× faster and ≥95% accurate vs Rust line diffs.
- **Safety, measured not asserted:** in a red-team set of 100 sabotaged components (hidden network call, undeclared file write, non-deterministic build), the fraction caught before execution. Target: 100% for Lattice; Rust's baseline is recorded honestly.
- **Performance floor:** within 10% of the Rust equivalent on CPU and memory, builds bit-for-bit reproducible in 100% of runs. A safety win bought with a 2× slowdown is a loss.
- **Cost per task:** tokens consumed per completed task — a language models write poorly costs more per task regardless of its elegance.

If Lattice fails these targets at Stage 1, it stays a policy/tool language and Rust remains the systems language — the proposal is falsifiable by design.

## Risks

- **The training-data cliff is real.** Models write Rust well because the internet is full of it; they will write Lattice badly at first, possibly for years. Mitigations: keep surface syntax close to Rust/TypeScript idioms, ship a large checked example corpus with the spec, and use structured errors as an in-loop teacher. This risk alone justifies Rust-first.
- **Building a language is a multi-year sinkhole.** Compiler, formatter, language server, debugger, package story, and docs must all exist before Stage 2 is testable. The staged plan caps the blast radius — Lattice can die at Stage 1 without touching the OS — but the opportunity cost against improving the Rust toolchain is the honest price.
- **Verification theatre.** "Machine-checkable" can decay into checking trivia while real bugs (wrong logic, wrong policy) sail through. Capability types and `proves` clauses constrain *power and contract*, not *intent*; the external judge and human approval remain necessary.
- **Ecosystem isolation.** Every library must be wrapped through the FFI or rewritten; some Rust crates never will be, leaving Lattice components second-class in those areas permanently.
- **Premature freeze.** Designing the language before the OS's state graph and capability model settle risks baking in the wrong primitives. Hence: spec and interpreter now, no dependent components until those designs lock.
- **Two-language complexity.** During the (possibly permanent) transition, agents and supervisor must be fluent in both — a real tax, paid for a benefit still hypothetical until the scoreboard says otherwise.

## Open questions

- Row-typed effects (Koka-style, flexible, harder to render) or a flat capability list (simpler, trivially displayable in the supervisor view)? Current lean: flat list for v1 — supervisor legibility wins.
- Where is the Rust/Lattice boundary in the kernel? This proposal assumes "never," but a capability-typed language is arguably *most* valuable in drivers. Does a Stage 4 experiment — one leaf driver, e.g. a virtio queue handler — change that?
- Who owns the language's evolution: a versioned spec in the state graph, changed only through the same judge-and-approval gate as OS code? If agents can evolve their own language, what stops drift away from human readability — an automated readability score on the scoreboard?
- How much determinism can we afford? Is recorded replay (non-determinism allowed, every input logged and hash-chained) acceptable, or does it quietly break fork-replay guarantees?
- What is the minimum viable corpus — how many checked Lattice examples must exist before agent success rates are measurable, and do we generate them with Rust-written transpilers or by hand?
- If Lattice wins, does it stay ours, or go open-source (with the governance burden that implies) to attract the training data and tooling it cannot grow alone?
