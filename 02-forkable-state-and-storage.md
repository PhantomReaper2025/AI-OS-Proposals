# 02 — Forkable State & Storage: The Typed Object Graph

> **Status:** Proposal — load-bearing (state). As amended 2026-12-13: three state domains.

## Summary

Replace the filesystem with a single content-addressed, typed object graph in which every piece of system state — code, configuration, data, agent memory, service definitions — is an immutable, versioned object identified by its hash, and every change creates a new version linked to its parent. A running system is a named pointer (a *head*) to one root object; forking the whole OS is creating a new head, which costs a pointer write, not a copy. Branches diverge through copy-on-write at object granularity, are resolved winner-takes-all by an external judge (losers stay on the timeline and can be mined for individual changes), and are reclaimed by garbage collection rooted at live heads and pinned objects. A semantic index over the graph lets agents find any object by meaning, type, provenance, or dependency in one query instead of walking trees and grepping text. This layer makes the headline claims physically possible: parallel forks with zero interference, instant undo, a complete auditable timeline, and search faster than any Linux — the question Linux answers with a filesystem walk, this system answers with an index lookup.

## Proposal

### The object model

Every object has: a content hash (BLAKE3 over its canonical serialization), a type tag from a closed registry (`Code`, `Config`, `Dataset`, `Blob`, `ServiceDef`, `AgentMemory`, `TaskGraph`, `Capability`, …), a schema version, a payload, and metadata — parent version hash, authoring agent/human, the task that produced it, timestamps, and a readable label. Objects are immutable; "editing" writes a new object whose parent is the old one. Large payloads are chunked into a Merkle tree of ≤1 MiB content-defined chunks (rolling-hash boundaries), so a one-line change to a 1 GB dataset re-stores only O(changed) chunks, not the file.

The *system root* is itself an object: a manifest mapping role names (`kernel-config`, `service:network`, `dataset:users`, …) to object hashes — git's tree / Nix's closure idea, applied to the entire machine. A head is a mutable named reference (`main`, `agent-7/task-42`) to a root hash. Booting a head = materializing its closure. There is no other state: if an object isn't reachable from a root, it doesn't exist and is GC-eligible.

### Forking: mechanism and cost model

Fork = allocate a new head pointing at the same root hash. Divergence is copy-on-write at object granularity: when an agent on branch B modifies an object, only the new version of that object and its ancestors up to the root are written (path copying, as in persistent data structures and ZFS); everything else is shared by hash. The cost model:

- **Fork creation:** O(1) — one pointer write. Target **<1 ms, zero bytes copied**.
- **Storage overhead:** O(objects actually changed), never O(system size). Ten agents forking a 20 GB system and each changing 50 MB cost ~500 MB total, not 200 GB. Identical hashes mean identical bytes, so the disk/page cache is shared across branches automatically.
- **Write amplification:** bounded by tree depth. With manifest fan-out of 256, a 10⁶-object system has a root path of ~3 levels; one leaf edit writes ~3 manifests + the leaf + new chunks. Target <5 ms added latency per transaction, batched.

Branch metadata tracks a *divergence meter* — count and bytes differing from the fork point — shown in the supervisor UI and used to flag branches becoming expensive to evaluate or mine.

### Transactions

All mutations go through a transaction API: an agent stages object writes against a base root hash; the store commits them atomically as a new root via compare-and-swap on the head. If the head moved meanwhile, the commit fails cleanly and the agent re-applies its staged *change-list* — itself a first-class object — onto the new base, mechanically rather than by re-diffing text. No locks are held across agent think-time, so the store never serializes the swarm.

### Resolution: winner-takes-all, plus mining

Friday's proposed default stands, with one refinement. The external judge boots each candidate head in a sandbox, runs the task's tests and the standing scoreboard benchmarks, and scores them. The winning root is promoted to `main` by moving the head pointer — atomic and reversible, since the previous root stays addressable. Losing heads move to `archive/<task>/<agent>`, read-only. **No automatic merge of two system states, ever** — automatic merge is where this design dies; it is a research problem for text and unsolved for running systems.

The refinement is *cherry-pick mining*, which recovers most of merging's value at a fraction of the risk. Every branch's divergence is an explicit typed change-list (object X: version a → b, task T, rationale), so a coordinator can re-apply a *single* change from a loser onto the winner as a new small transaction, judged like any other. Mining is deliberate and per-change; merging would be automatic, whole-state, and unjudged.

### The timeline

History is a DAG of roots, but the supervisor sees a linear mainline with side branches — git's mental model lifted to the whole OS. Each mainline node is a judged, promoted state carrying its winning change-list, judge scores, cost (tokens, wall time), task, and a coordinator-written summary. The supervisor can view any node's typed diff against its parent, fork an experiment from any historical node in <1 ms, and roll back by repointing `main` at an earlier root — target **<5 s to a bootable previous state**, since no data moves, only cache warmth is lost. Rollback is the same operation as promotion, run in reverse.

### Semantic index and search

A derived, rebuildable index is maintained incrementally on every commit (index data is versioned, but never authoritative — it can always be rebuilt from the graph, so an index bug is a performance bug, never a correctness bug). It indexes per object: type/schema, full text of textual payloads, embeddings of payload + label + rationale, dependency edges (what references this hash; what it references), and provenance (task, agent, judge verdicts). Queries are typed and composable: "all `Config` objects changed by failed tasks last week"; "objects semantically near *TLS termination* that `service:network` depends on." Targets over a 10⁶-object graph: **p95 <50 ms structural, <200 ms semantic** — versus Linux `find`/`grep` walks of seconds-to-minutes returning unstructured text. Reverse-dependency lookup ("what breaks if I change X?") is one query here and effectively unanswerable on Linux. That asymmetry is a core reason agents finish tasks faster on this OS.

### Garbage collection

Reachability roots: live heads, archived heads inside the retention window, judge-pinned objects (every promoted mainline root is pinned permanently), and objects referenced by running services. Collection is mark-and-sweep over the hash graph, mark phase parallelized. Defaults: losing branches retained 30 days for mining, then heads drop; their objects survive only if reachable elsewhere (shared chunks usually are, so real reclaim is mostly branch-unique changes). Agents cannot pin their own branches or alter retention — that closes the "agent fills the disk with immortal forks" failure. GC plans are themselves objects the supervisor can inspect before a run. Target: steady-state overhead **≤1.3×** live mainline closure size under a 10-agent swarm, versus 2–5× routinely seen with retained snapshot history.

## Key decisions

1. **One graph for everything** — code, config, data, memory under one versioning/GC discipline, so cross-domain changes ("which config change accompanied this code change?") are single transactions.
2. **Immutability + path copying as the only mutation mechanism** — no in-place writes anywhere. This is what makes forks O(1) and rollback a pointer move.
3. **Winner-takes-all; automatic merge explicitly banned.** Losers archived and minable, never blended.
4. **Change-lists are first-class objects** — rebase, mining, audit, and the supervisor diff view all consume the same artifact.
5. **The index is derived, never authoritative.**
6. **Judge and GC roots live outside the agents' write path.**

## Alternatives considered

- **Nix store** — *Steal:* content-addressed store, closure-based system definitions, atomic generation switching (NixOS generations are the direct ancestor of head promotion/rollback). *Reject as the whole answer:* Nix versions packages and configs, not arbitrary live data, agent memory, or running state; it has no divergent-branch semantics, no semantic index, and GC reachability only from profile roots. We generalize its store to all state and add branches.
- **Git** — *Steal:* Merkle DAG history, cheap branches, commits as first-class change objects, the mainline-plus-branches mental model. *Reject as the layer:* text files in one repo, no types, no cross-domain atomic transactions, no typed queries — and its answer to divergence is merge, the operation we ban. We keep the history shape, discard merge and file granularity.
- **ZFS/btrfs snapshots** — *Steal:* block-level copy-on-write, near-free snapshots; our chunk store may be implemented on one early on. *Reject as the design:* snapshots are semantically blind — they know bytes changed, not what, who, or why; no provenance, no search, and snapshot sprawl with manual pruning is a known operational pain. We take CoW and add meaning.
- **CRDTs** — *Steal:* convergent concurrent editing, adopted as the *payload* model for the few types that need it (agent memory notes, collaborative documents). *Reject as the global model:* CRDTs guarantee convergence, not correctness — a swarm can converge onto a broken state; they can't express whole-configuration atomicity, and convergence discards the judged linear mainline.
- **Filesystem + database sidecar** (the Linux status quo) — rejected outright: two versioning disciplines, no cross atomicity, no provenance, search by walking.

## How we prove it's better

Against NixOS and Ubuntu on identical hardware, running identical agent tasks:

- **Fork latency:** whole-system fork **<10 ms p95** vs. Linux VM/filesystem snapshot or container clone at seconds-to-minutes — target ≥100× faster.
- **Rollback:** boot any prior mainline state in **<5 s** vs. minutes for Linux restore workflows — ≥50×.
- **Parallel experiments:** 10 agents fork/modify/submit candidates for one task in **≤1.2×** a single agent's wall time (excluding model think-time) at **≤1.3×** storage; the Linux VM/container equivalent is expected at ≥3× wall time and ≥5× storage.
- **Search:** reverse-dependency + semantic query **<200 ms p95** over 10⁶ objects vs. 10 s+ of `grep -r` returning unstructured text — ≥50×, with typed results.
- **Audit:** 100% of mainline changes carry author, task, rationale, and judge score, mechanically verifiable from the graph. Linux baseline: whatever logs happen to retain.
- **Stability:** zero unbootable mainline states — every promoted root passed a sandbox boot by the judge before promotion; an untested change physically cannot reach `main`.

## Risks

- **Write amplification / store performance** on write-heavy workloads (builds, data churn) — hashing plus path copying could lose to a raw filesystem. Mitigation: content-defined chunking, batched transactions, coarse-grained `Blob` versioning for large high-churn payloads. This is the biggest technical risk and must be benchmarked first.
- **GC cost at scale** — marking a 10⁸-chunk graph may force a generational collector. Mitigation: incremental/concurrent marking, background judged GC.
- **Mining becomes de-facto merging** if coordinators routinely cherry-pick dozens of changes per loser. Mitigation: per-change judged transactions, divergence meter, per-task mining budget.
- **Index cost/lag** — embeddings on every commit cost compute. Mitigation: semantic fields eventually consistent; structural fields synchronous; staleness degrades search, never correctness.
- **Single-store blast radius** — one store bug threatens everything. Mitigation: immutability (bugs corrupt new writes, not history), periodic re-hash verification of sampled chunks, and the Linux guest remains independently bootable.

## Open questions

1. **Chunk-store substrate for v1:** object layer on top of btrfs/ZFS CoW (fast to prototype, inherits snapshot machinery) or a native chunk store (cleaner, much slower to reach)? Prototype-on-btrfs is pragmatic, but the abstraction boundary must keep the substrate replaceable.
2. **Running-process state:** this proposal versions *stored* state, not live processes/sockets/GPU state. Is fork-at-rest (services restart from their `ServiceDef` on the new head) sufficient for v1, or do we need CRIU-style checkpointing into the graph for a true "fork a running system"?
3. **Retention economics:** is 30 days right for losing branches, and how is pinning metered/presented so archives don't grow without bound?
4. **Schema evolution:** when object types change version — migrate eagerly, lazily on read, or never (readers handle all historical versions)? This shapes long-term complexity more than any other choice here.
5. **Multi-machine:** content addressing makes replication trivial and verifiable, but judge promotion across machines raises a consensus question this proposal defers. Single-machine first — confirm or challenge.


---

## Amendment 2026-12-13 — external review fixes (see doc 13)

The original text let a winning branch replace mainline as a whole snapshot, and let undo repoint mainline at an older root. That can destroy anything created in between. **The following rules supersede that model wherever they conflict:**

1. **Three state domains, three fork rules.**
   - *System state* (code, configuration, service definitions): forkable, rollbackable, winner-takes-all as described above.
   - *User data* (the human's files and anything they create): **never rolled back.** Forks read it copy-on-write; nothing a fork does can delete or revert the live version.
   - *External effects* (anything that leaves the machine — messages sent, orders placed, trades executed): **outside fork semantics entirely.** See proposal 05's amendment: forks act on recorded/mocked effects; real effects happen only on mainline, after approval.
2. **Commit is a change-list, not a snapshot swap.** A winning fork's divergence is applied as its typed change-list onto the *current* mainline head — which may have moved since the fork was taken — and the result is re-judged before it becomes the new head. If the change-list no longer applies cleanly, the fork goes back through the loop; it never overwrites mainline wholesale.
3. **Undo is domain-scoped.** Rolling back system state never touches user data. The timeline view must show the two domains separately, so the supervisor can see exactly what an undo will and will not change.
