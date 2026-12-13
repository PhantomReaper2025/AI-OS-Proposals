# 13 — External Review (Claude, 2026-12-13) and Friday's Reconciliation

> **Status:** Review record — the evidence trail for the amendments. Not a build input.

*Redaction note (2026-12-13): money figures and money-constraint mentions in the quoted review below were redacted at Phantom's instruction — money decisions are his alone and are not recorded in this repo. No technical claim was changed.*

An outside reviewer (Claude, reviewing cold from this repo) read all 13 files and returned the review below. Friday then checked the review's factual claims against primary sources before accepting any of it. Verdicts and the fixes applied to the documents follow the review. The review text is reproduced verbatim as received.

---

## The review

> I've read all 13 files. **The safety thinking is strong, but it isn't one design yet**, so I wouldn't build from docs 01–11 as they stand.
>
> **Keep:** the judge that agents can't edit, the kill criteria and caps in 12, the "where we lose" list in 06, and the approval screen in 08.
>
> **Fix these first**
>
> 1. **You can lose data.** A winning fork replaces mainline as a whole snapshot, and undo jumps back to an older one. Anything changed in between, including your own files, disappears from the live system. Keep user data out of rollback, and apply a fork's *changes* to the current mainline, then re-test. Forks should also never do things that can't be undone, such as placing a real trade in XAU Lab.
> 2. **Split work can't be recombined.** The coordinator divides a task among workers, but only one fork wins. Use winner-takes-all for competing attempts, and a merge queue (one at a time, re-tested) for different pieces.
> 3. **There are two different kernels.** 01 puts drivers and services inside the kernel for speed. 04, 07 and 10 move them out so a crash stays contained. You can't promise the benefits of both, and the README's conflict list misses this.
> 4. **The Phase 1 test will likely fail for the wrong reason.** It wants the swarm 30% faster at equal or lower usage, but 05 says parallel forks multiply usage. Compare 1 attempt with 4 on the same model, measuring pass rate and usage per pass.
>
> **Reality check**
>
> - **Forking doesn't need a new OS.** Research prototypes on Linux already save and restore files plus process memory in about 2 to 11 ms. 06 compares against VM clones taking minutes or snapshots taking seconds.
> - **Asterinas is less ready than 01 suggests.** Its speed figures were measured on one CPU core, and without KVM support your Linux guest would run by slow emulation.
> - **The envelope doesn't cover the design.** 07 estimates 3 to 6.5 person-years of formal verification, which 12's 9 to 15 month roadmap leaves out. Its cap also can't cover acquiring a host plus model usage.
>
> **What I'd do:** reopen "Linux is a guest, not the foundation". 01 says building on Linux was rejected without a prototype, which goes against your own rule of measuring claims. Build 12's loop on Linux, and write a kernel only if measurements show you need one.
>
> Sources: DeltaBox (rollbackable sandboxes for AI agents); Fork, Explore, Commit (OS primitives for agents); the Asterinas paper; the Asterinas book (virtualization support).

---

## Friday's reconciliation

The review's sources were checked before anything was accepted:

- **Asterinas / KVM — confirmed.** The Asterinas book states it "does not yet support hardware-assisted virtualization (KVM)", so QEMU on it runs under TCG software emulation. The paper's performance-parity numbers were produced in single-CPU QEMU configurations, and its own retrospective describes parity "in single-core settings". Proposal 01 quoted the headline numbers without either caveat. **Fix applied to 01.**
- **Forking on Linux — confirmed, and it cuts deeper than the review says.** *Fork, Explore, Commit* (Agentic OS Workshop, ASPLOS 2026) already implements copy-on-write branch contexts on Linux (BranchFS): sub-350 µs branch creation, under 1 ms commit for small changes — and, notably, it uses *first-commit-wins*, the same resolution rule as our winner-takes-all. So the fork mechanism is neither novel nor a moat, and 06's fork row compared against a strawman (VM clones). What the paper itself says no existing mechanism provides is the full set: typed whole-system state, process/memory/device coherence, and external-effect semantics in one design. The moat claim moves there, and the burden of proof moves with it. **Fix applied to 06.**
- **Formal verification budget — confirmed by our own numbers.** 07's table budgets 2–4 person-years (capability checker) + 1–2 (fork engine) + 3–6 person-months (watchdog chain) ≈ 3.5–6.5 person-years, inside a 9–15 month part-time roadmap. Both cannot stand. **Fix applied to 07 and 12:** verification scope is cut to fit (watchdog chain fully, the other two reduced to model-checked invariants) until a later gate re-funds it.
- **Data loss (point 1) — accepted as the most serious flaw.** Whole-snapshot winner replacement plus whole-snapshot undo can destroy user data created between forks, and fork semantics say nothing about irreversible external effects. **Fix applied to 02 and 05:** state is split into three domains (system / user data / external effects) with different fork rules for each, and a winning fork now commits as a *change-list applied to current mainline and re-judged*, never as a snapshot replacement.
- **Split work (point 2) — accepted.** Winner-takes-all is now scoped to *competing attempts* at the same task. *Complementary pieces* of a decomposed task integrate through a merge queue: one at a time, re-tested after each. **Fix applied to 05.**
- **Two kernels (point 3) — accepted, and it was Friday's miss in the README conflict list.** 01's framekernel buys speed with language-enforced isolation in one address space; 04/07/10 buy containment with hardware isolation. Both benefit claims cannot be held at full strength simultaneously. **Added to the README as conflict #6**, with the tiering question stated explicitly; it is *not* resolved by this amendment — it needs a decision, not an edit.
- **Phase 1 metric (point 4) — accepted.** "≥30% faster at equal or lower cost" punishes parallelism for its known usage profile. Replaced with: same model, 1 attempt vs 4 attempts, compared on **pass rate and usage per pass**. **Fix applied to 12.**
- **The spend cap vs the host — accepted.** The cap was written as if it covered the gate; the KVM host (not yet existing, not authorised) is separate. **12 now states this plainly.**
- **"Reopen Linux as foundation" — partially accepted.** Building 12's loop on stock Linux first is already the roadmap's Phase 1; this review strengthens it from "spike platform" to "the burden-of-proof platform": the native kernel is written only if scoreboard measurements on the Linux-hosted loop show a wall the loop cannot cross. That is the project's own measure-first rule applied to its biggest decision. It does **not** pre-decide the final architecture in either direction — the locked decision (Linux is a guest in the *target* design) stands until measurements, not arguments, move it. Phantom's call if he wants it reopened as a design question now rather than after Phase 1.

## Fixes applied in this commit

| Doc | Change |
| --- | --- |
| 01 | Amendment: Asterinas readiness caveats (no KVM → TCG guest, single-core benchmarks); guest performance target suspended; isolation-tiering question flagged as conflict #6. |
| 02 | Amendment: three state domains; commit = change-list applied to current mainline + re-judged; user data is never rolled back; external effects are outside fork semantics. |
| 05 | Amendment: two resolution modes (race vs merge queue); forks get recorded/mocked external effects — real effects only on mainline, after approval. |
| 06 | Amendment: fork-row baseline corrected to best Linux mechanisms (BranchFS, CRIU-class restore); fork speed alone is not the moat. |
| 07 | Amendment: verification scope cut to fit the roadmap; full proofs deferred behind a later gate. |
| 12 | Amendment: Phase 1 criterion 3 replaced (pass rate + usage per pass, 1 vs 4 attempts); envelope scope clarified (model usage only; host separate and unauthorised). |
| README | Conflict #6 added (two kernels / isolation tiering); review linked. |
