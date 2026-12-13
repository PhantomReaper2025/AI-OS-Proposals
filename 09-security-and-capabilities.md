# 09 — Security & Capabilities

> **Status:** Proposal — load-bearing (capabilities & security).

## Summary

This OS has no root, no sudo, and no ambient authority: nobody can do anything merely because of *who* they are. Every action requires a capability — an unforgeable token naming specific objects and actions, minted for one task, time-boxed, revocable in one step. The human supervisor approves grants above a policy threshold; a small trusted core is the only component that can mint, check, and revoke; an external judge the agents cannot edit decides which forked states become *proven*. Agents never hold raw credentials, get no network by default, and cannot turn untrusted content into privilege. Every object carries signed provenance — which agent, model, and task produced it — and every capability event lands in a hash-chained audit log that is the supervisor's timeline.

## Proposal

### The capability model

A capability is a tuple: **(subject, object set, action set, constraints, expiry, parent)**. Objects are typed, content-addressed — a code module, dataset, device, endpoint, vault lease — never paths or global namespaces. Actions are verbs per object type (`read`, `modify`, `execute`, `spawn`, `egress-to`), never blanket "access." Constraints carry read-only, budgets, single-use, fork-local-only.

1. **No ambient authority.** An agent starts with exactly its task envelope — no inherited environment, no home directory, no default network. What isn't in the envelope doesn't exist for it.
2. **Attenuation only.** A holder may derive a *weaker* capability (fewer objects, actions, lifetime) for a sub-agent or tool, never a stronger one.
3. **Time-boxed by default.** Grants live for the task window plus a margin — minutes to hours — enforced by the core. Long-lived grants exist only for named services, individually reviewable.
4. **Revocable in one step.** Revoking a parent invalidates its derived subtree. The timeline's "kill this task" action revokes the envelope, freezes its forks, stops its processes.
5. **Forks don't smuggle privilege.** Forked state gets attenuated capabilities (only the sub-task's objects). A promoted fork's objects arrive with provenance intact but *without* live capabilities — acting on them needs fresh grants.

### Minting, approval, the trusted core

Only the **capability core** mints: a small service (target: a few thousand lines, auditable, no plug-ins, no agent-writable config). Agents request; the core checks policy; the human approves above the line.

- **Below the line** (auto-minted, but logged): reads within declared scope, fork-local writes, spawning sub-agents with attenuated envelopes.
- **Above the line** (human approval): new object class, any egress, any vault lease, grants longer than the task window, any action on proven state. The prompt shows the *origin chain* — what content or tool output produced this request — where prompt injection hides.
- **The human is under capabilities too:** broad *approval* power, narrow *direct-action* power. Destructive classes (proven state, vault operations) need fresh explicit confirmation per grant, not a standing session right.

### Sandboxing agents and the Linux guest

Each agent runs in its own sandbox domain: a namespace where only envelope objects are nameable, no raw host syscalls, CPU/memory/write budgets enforced from outside. Agent-generated code runs in a stricter sub-sandbox until judge-promoted — written by a trusted agent does not mean trusted.

The Linux guest is a legacy compartment, not a peer: virtualised, mediated devices, no access to the capability store, vault, or audit log; its filesystem is a brokered projection of granted objects; its network obeys the same egress policy.

### Supply chain for AI-written code

Most code here is AI-written, so provenance is the security model.

- **Every object records its origin:** producing agent, model name/version, task ID, input hashes, and the judge result that promoted it. Incomplete provenance means no proven state.
- **Three tiers:** *draft* (any fork, unsigned, disposable), *tested* (passed the automated gate), *proven* (judge-signed over object hash + provenance). Only proven objects can be granted outside a fork; the core verifies signatures at grant time.
- **The judge is outside agent reach:** tests, thresholds, and signing keys live in the judge environment; changing a test is itself an above-the-line change.
- **No floating dependencies.** External code enters only as pinned, content-addressed intake objects with source, hash, and licence recorded. "Download latest and run" is in no capability set.
- **Builder tooling is supply chain too.** The coding harness (jcode) ships telemetry on by default; Phase 0 disables it and *verifies* the disable — config inspected, traffic observed — and pins the version.

### Secrets, egress, and prompt injection

**Vault.** Agents never see raw credentials. A vault service in the core's domain brokers their use: it makes the authenticated call itself, or issues a single-purpose, minutes-lived token bound to one endpoint and task, returning only the redacted result. Leases are above-the-line, time-boxed capabilities, and each *use* is logged with its request shape, so the timeline shows what a secret was used *for*.

**Egress.** Egress is a per-task capability: endpoint allowlist (domain + port + protocol), byte/time budget, purpose shown at approval. A core-domain proxy enforces the list, resolves DNS itself (no agent DNS, no raw-IP tunnelling), and logs destination and volume — the exfiltration choke point: a manipulated agent can only send to approved endpoints within an approved budget.

**Prompt injection is an OS-level threat.** The defining attack is content — a page, document, tool output — that talks an agent into misusing legitimate capabilities. The OS, not the model's judgement, contains it. Every object carries an origin label: human instruction, coordinator instruction, agent output, tool output, external content. Only the first two are *instruction-class*; the rest are *data-class* by construction and cannot be relabelled. **Data cannot mint:** a request whose origin chain traces to data-class content escalates automatically to human approval, triggering content shown verbatim. **Taint propagates:** objects derived from data-class input are tainted, capabilities over them capped at fork-local until judge or human clears them — core-enforced metadata, not a promise in a prompt.

### Audit log: the timeline is the log

Every mint, above-the-line use, revocation, vault lease, egress grant, signing, and fork promotion appends a hash-chained record to an append-only log, anchored periodically externally. The supervisor's timeline — branches, approvals, costs, undo points — is a *view over this log*, not separate UI state.

### Honest costs

- **Performance:** checks, hashing, sandboxing, and proxying cost single-digit to low-double-digit percent on I/O-heavy work, plus latency on first access to a new object class.
- **Convenience:** agents stop and ask — new endpoint, new object class, longer window. Badly tuned policy causes approval fatigue: a supervisor who approves everything is a rubber stamp.
- **Complexity:** policy, taint, and provenance are new code with new failure modes, including locking the system out of its own maintenance; break-glass recovery (host-level, loudly logged) is necessary and itself an attack surface.

## Threat model

| # | Scenario | Containment |
|---|---|---|
| 1 | Agent goes wrong mid-task, tries to delete/corrupt state | Envelope covers only its task's objects; proven state outside its actions; revocation freezes its forks; damage bounded to its own draft fork |
| 2 | Prompt injection: fetched page orders exfiltration | Data-class content cannot mint; egress default-deny, approved endpoints/budgets; origin chain shown at approval |
| 3 | Compromised swarm worker attacks siblings | Attenuated per-worker envelopes, separate sandboxes, access only via core-mediated logged hand-offs |
| 4 | AI-written dependency contains a backdoor | Pinned hashed intake; provenance required; sandboxed until judge-promoted; substitution breaks the signature |
| 5 | Malware/escape attempt in the Linux guest | Virtualised, mediated devices, no native credentials, brokered projections only |
| 6 | Provider API key stolen from an agent | Agents never hold it; vault brokers calls or issues single-purpose minutes-lived tokens |
| 7 | Long-running agent accumulates privileges | Envelopes expire; derivation only attenuates; standing grants enumerated on the timeline |
| 8 | Losing fork's objects smuggled into mainline | Promotion is a judge operation, not a copy: provenance/tier re-checked; fork capabilities don't transfer |
| 9 | Agent edits the tests that judge it | Judge, tests, keys outside agent reach; test changes are above-the-line |
| 10 | Expired/revoked capability replayed | Core validates live at check time; no self-contained bearer tokens |
| 11 | Builder telemetry leaks code/metadata | Phase-0 disable-and-verify, pinning; egress policy applies to tooling too |
| 12 | Supervisor session hijacked to approve bad grants | Approvals logged, time-boxed, per-grant for destructive classes; session approves but cannot silently execute |

## Key decisions

1. **Capabilities, not identities, are the only authority** — no root, no ACLs, no ambient rights for any process, human included.
2. **A small separate core mints and checks**; agents request, policy filters, humans approve above the line.
3. **Attenuation-only delegation, default time-boxing, subtree revocation** for every grant.
4. **Instruction/data separation enforced by the core** (origin labels, taint) — injection becomes OS-contained, not a hope about model behaviour.
5. **Provenance + judge-signing as the price of proven state**; draft is cheap, proven is earned.
6. **Vault brokering for all secrets**; raw credentials never exist in agent address space.
7. **Default-deny per-task egress** via a core-domain proxy — agents, guest, and tooling alike.
8. **Audit log and timeline are one system**, hash-chained, externally anchored.

## Alternatives considered

- **Unix model (root + users + ACLs):** familiar and fast, but ambient authority is exactly what a manipulated agent abuses. Rejected natively; survives only inside the guest.
- **Role-based access control:** roles decay into ambient authority and describe *who*, not *what this task needs*. Rejected.
- **Containers as the sandbox story:** weak boundary — shared kernel, broad syscalls, no per-task authority.
- **A full VM per agent:** strong isolation, but whole-VM fork/merge fights forkable state and multiplies cost. Reserved for the guest and unpromoted code.
- **Pure capabilities, no human approval:** elegant and faster, but policy alone would decide the highest-stakes grants — and policy is produced by the same process as everything else. The human gate is deliberate friction.
- **Trust the model's alignment:** rejected; it fails on the daily injection scenarios.

## How we prove it's better

Run the suite against a conventional Linux baseline; publish the numbers.

- **Containment suite:** the twelve scenarios as automated red-team tasks. Metric: blast radius (objects damaged, bytes exfiltrated, proven objects touched). Target: zero proven objects touched, zero unapproved egress.
- **Revocation drill:** kill a running task mid-write; time until all derived capabilities fail checks. Target: under one second, verified by attempted use.
- **Audit completeness:** a fuzzer performs randomised privileged actions for an hour; 100% must appear in the log with correct origin chains, hash chain verifying against the external anchor.
- **Approval quality:** seeded injection-driven requests mixed into a week of simulated tasks; how many reach the human with a correct, readable origin chain (target: all) — testing the gate, not the model's refusal.
- **Overhead benchmark:** the OS scoreboard (boot, fork, object I/O, build, task completion), security on vs. checks-disabled. The tax is published; exceeding an agreed ceiling is a design bug.

## Risks

- **Approval fatigue collapses the human gate** — the weakest failure point. Tuning and batching mitigate; they don't eliminate it.
- **The core is a single point of compromise.** Small and auditable reduces risk; a core bug is still total. It gets the most conservative engineering and least feature pressure.
- **Origin labels and taint will sometimes be wrong.** Mislabelled instruction-class content is an injection path; mislabelled data blocks work. Expect incident-driven tuning.
- **Policy complexity grows until nobody can reason about it.** Defence: simplify policy that can't be explained on the timeline view.
- **Overhead lands on the wrong workloads** (hashing huge binaries, proxy latency), tempting "temporary" bypasses that become permanent.

## Open questions

1. Where is the auto-mint line? The initial threshold is a guess until real task traces exist — start strict and loosen with data?
2. How small can the core stay once policy, taint, and vault brokering want to live near it?
3. How are guest broker capabilities represented so a compromise can't replay them after the task ends?
4. Who holds judge signing keys, and what's the rotation story when a key is suspected?
5. What must an approval prompt show for a non-expert to judge an origin chain in under ten seconds?
