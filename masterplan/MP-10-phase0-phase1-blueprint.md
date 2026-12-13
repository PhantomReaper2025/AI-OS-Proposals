# MP-10 — Phase 0 + Phase 1 Implementation Blueprint

> Authority: doc 00 wins every conflict. Doc 12 as amended is binding: criterion 3 is **pass rate + usage per pass, 1 vs 4 attempts, same model** — the original ≥30% wall-clock criterion is superseded, unused below. The envelope covers usage only; the host is a separate gate Phantom opens. No money figures appear here. Confidence: **H** = primary source + convergent practice, **M** = inference from analogues, **L** = settled only by a §1 measurement.

---

## 1. Phase 0 measurement list

### 1.1 Method, fixed once for all rows

(i) **Distributions, not best runs.** Doc 20 §2 requires ≥10 runs (30 for latency), median + p95 + p99, same hardware, same day, scripted. LMbench's harness embodies this: repeat an idempotent operation, collect repetitions, report the median (http://manpages.ubuntu.com/manpages/xenial/lmbench.3.html). Phoronix Test Suite practice adds the environmental half: one variable at a time, baseline first, hardware/kernel/driver metadata saved with every result (https://christitus.com/how-to-benchmark-in-linux/). Adopt the stricter union. (ii) **Interleave arms** (A-B-A-B) so drift cannot masquerade as an effect. (iii) **USE check:** Gregg's method — for every resource, Utilisation, Saturation, Errors (https://www.brendangregg.com/Slides/FISL13_USE_Method/) — on the host during each block (`mpstat -P ALL`, `vmstat`, `iostat -xz`, `free`, PSI). A block where the *host* was saturated (swap >0, sustained NVMe queue) is discarded and logged; saturation, not utilisation, disqualifies. (iv) **Coordinated-omission guard.** Gil Tene's problem: a closed-loop generator that waits for a response before issuing the next request omits exactly the samples that would have been slowest, so p99 looks healthy during a stall (https://loadtester.org/coordinated-omission). Fix: open model — fixed schedule, latency charged from *intended* start, as in wrk2/HdrHistogram correction (https://cd-linux.club/coordinated-omission-problem-p99-latency-benchmarking/). It bites in rows 7, 9 and the judge's HTTP check (task 2): measured open-loop at a stated offered rate. Elsewhere, warm-up runs are labelled and reported separately (doc 06 rule 4), never silently dropped.

**DECISION:** harness is a versioned repo `scoreboard/`: `run.sh <row> <arm>`, raw samples as CSV/JSON, `env.txt` per block (kernel, QEMU, Nixpkgs pin, governor, model ID), `RESULTS.md` generated from raw data. Changing a task/baseline/definition mints v2; v1 is never overwritten (doc 06 rule 2). **Confidence: H. Falsifier:** identical back-to-back blocks differing >10% in median = the harness is the variance source; no freeze until explained.

### 1.2 The list

Doc 20 §2 has no literal `[MEASURE IN PHASE 0]` strings; the markers are its “confirmed by measurement in Phase 0”, “baselines measured”, “reference hardware named”, and doc 06's indicative ranges. On three baselines (tuned Ubuntu LTS Server, NixOS, Arch server) unless stated:

| # | Quantity | Method — tool / shape / reps / statistic |
|---|---|---|
| 1 | Boot to agent-ready (row 1) | Host timer from QEMU start to harness health-endpoint success + `systemd-analyze` in guest. Cold (cache dropped, guest off) is the headline; snapshot-resumed reported alongside (resolves doc 06's open question). 30 runs/arm, median+p95+p99. |
| 2 | Idle RAM (row 2) | Guest idle 5 min, agent resident: `free -m`, `/proc/meminfo`, PSS of agent process, plus host-side QEMU RSS — reported separately; conflating them is a known cheat. 10 samples × 3 boots, median. |
| 3 | Fork-a-system (row 3) | Three operations, never averaged (doc 20 conflict 1): (a) btrfs snapshot only (§4), (b) snapshot + clone boot to agent-ready, (c) best composed Linux attempt (snapshot + CRIU-class restore). Host monotonic clock, 30 runs, half under a fixed `fio` write load (doc 06: fork costs hide in writes). Median+p95+p99 each. |
| 4 | Rollback (row 4) | §4.4 command to agent-ready with services *verified*, to a near and a far (10-back) target. 30 runs, median+p95+p99. |
| 5 | Time-to-find (row 5) | Frozen set: 30 structural + 20 semantic queries. Baseline only in Phase 0: scripted `grep -rn`/`find`, cold/warm labelled. No candidate number exists yet; none may be pre-claimed. 30 runs/class, p50/p95. |
| 6 | Agent task-completion (row 6) | The 10 tasks of §5.4, **1-attempt arm only** (the 4-attempt arm *is* Phase 1). Same model/settings; model time and system time logged separately (doc 06 rule 5). ≥3 full passes. Outputs: baseline pass rate p₁ and usage-per-pass U₁ — the numbers §6 is computed from. |
| 7 | Tool-call latency (row 7) | Open-loop (§1.1 iv): structured local operation vs baseline shell-spawn+parse, fixed offered rate below saturation, HdrHistogram-style recording from intended start. 3×60 s/arm, p50/p95/p99. |
| 8 | Build/test cycle (row 8) | One named component, warm cache: scripted rebuild + tests, cache state recorded. 10 runs, median+p95. One cold run, labelled, never mixed in. |
| 9 | Scheduler latency under load (row 9) | `cyclictest`-class wake-up measurement in guest under 4 and 16 background workers on a fixed CPU load; intended wake times are the reference. 3×120 s; p99 is the headline. USE block recorded simultaneously. |
| 10 | Learning curve (row 10) | **Definition only in Phase 0** (Friday's note on doc 20): freeze the 30-task set and day-1/30/90 protocol now; first measured in Phase 4. No number taken. |
| 11 | Fork storage overhead *(unmeasured dependency)* | Doc 02's ≤1.3× target is assumed, never measured. `btrfs filesystem usage` + exclusive/referenced bytes after 1, 4, 10 forks with 50 MB standard divergence. 5 reps. Decides whether 4-way parallelism fits the NVMe. |
| 12 | Judge overhead *(unmeasured dependency)* | One judge cycle (clone boot + tests + verdict, §5) on an unchanged state. 10 runs. If judging costs more than the short tasks it grades, the design is the bottleneck; know it now. |
| 13 | Early-exit saving *(unmeasured dependency for §6)* | From row 6 runs at no extra cost: distribution of time-to-first-verifiable-pass per task (fraction f of a run elapsed when a pass becomes detectable), by instrumenting the harness. |

**Done gate (docs 12/20):** rows 1–9 published, row 10 defined, rows 11–13 reported, tasks + goldens (§5.4) recorded, the doc-06 20-task set specified and frozen alongside them, ratio (§6) written, reference hardware named (the frozen class in MP-07 §2: Strix Halo / unified memory, one frozen instance). Any of rows 1–9 unmeasurable = Phase 0 kill criterion met. **Confidence: H** on method, **L** on numbers until taken.

---

## 2. Host setup

**Gate statement (binding):** no suitable KVM host currently exists (doc 12). This section authorises nothing; it specifies what the builder does *the day Phantom opens the gate*.

**DECISION — raw QEMU under a thin supervisor script, not libvirt, for Phase 1. Confidence: M-H.** The layers are not competitors: KVM is the kernel accelerator, QEMU the per-VM userspace/device process, libvirt a management daemon above QEMU storing XML definitions and generating the QEMU command line (https://cloudsat.io/learn/qemu-kvm-and-libvirt-explained; https://docs.netapp.com/us-en/netapp-solutions-virtualization/kvm/kvm-overview.html). Phase 1 is the opposite of libvirt's fleet case: ≤5 short-lived VMs (1 mainline + 4 forks) whose lifecycle is already owned by our coordinator (§5), generated from the guest's Nix flake, on coordinator-created btrfs snapshots. A second lifecycle manager (persistent XML domains vs our head store, §4.3) would disagree with the first exactly when a run crashes mid-fork. Raw QEMU gives one owner, a versioned command line, and QMP for judge health checks. **Reversal rule:** past one host, or if a VM must survive coordinator restarts, re-decide for libvirt. Scoped to the spike.

**DECISION — host OS minimal, not NixOS. Confidence: M.** The guest is NixOS because the guest is the experiment; the host's only jobs are KVM/QEMU, btrfs, judge, coordinator, storage. A minimal LTS server, packages pinned, minimises host variables (baselines are re-measured on this host in Phase 1 week 1 — they do not transfer between machines). NixOS-on-host couples host breakage to the same Nix evaluation the experiment depends on; a host that cannot boot cannot judge. Hardening: `/dev/kvm` only for coordinator/judge accounts; no agent credentials or listeners on the host except the judge's submission endpoint (§5.1); benchmark volume mounted without compression (compression on = fork timings measure the compressor; choice recorded in `env.txt`); CPU governor/turbo state fixed and recorded.

**VM shape** (one template, coordinator-generated): `qemu-system-x86_64 -machine q35,accel=kvm -cpu host -smp 2 -m 4096 -display none`, serial to file, QMP socket; **virtio only** — `virtio-blk-pci` (disk = the fork, §4), `virtio-net-pci` (isolated network, no host route except the submission port), `virtio-rng-pci`. No emulated devices: they would tax every I/O row. 2 vCPU / 4 GB is the *starting* size (4 forks + mainline must fit the doc-19 host concurrently); growth is by flake amendment with baselines re-taken. Each VM carries run/fork IDs, a timeout, and a host cgroup cap so a runaway fork cannot starve the judge.

---

## 3. NixOS configuration for the agent VM

**Layout (one flake, nixpkgs pinned, lock file committed):**

```
flake.nix                 # outputs: nixosConfigurations.agent, checks.*
hosts/agent/default.nix   # imports only; nothing else lives here
modules/base.nix          # minimal system: no X, no docs, volatile journal where safe
modules/state-layout.nix  # mounts: CoW volume vs tmpfs vs read-only store (§3.1)
modules/builder.nix       # non-root builder + harness service (§3.2)
modules/network.nix       # default-deny firewall; harness + submission ports only
modules/judge-client.nix  # submission client only — no judge code, no judge keys
tests/*.nix               # runNixOSTest checks (§3.3)
```

**3.1 State confinement — the load-bearing module.** NixOS already splits the world: `/nix/store` is content-addressed and effectively immutable, mutable state is whatever modules write elsewhere. Make that split *physical*: (a) `/nix/store` shared read-only into every fork (virtiofs share or `ro` snapshot mount) — a fork never writes it, so divergence excludes the largest, most-shared bytes by construction. (b) The **CoW volume** (§4) carries exactly: `/var/lib/agent-state`, `/home/builder/work`, the `/etc/nixos` working copy, and service state dirs enumerated in `state-layout.nix`. Anything unenumerated does not persist across a fork — a feature: undeclared state is how a “forkable system” becomes unforkable. (c) `tmpfs` for `/tmp` and judge-irrelevant logs. A NixOS assertion **fails the build** if any service declares a state path outside the list. **Confidence: M** — standard NixOS mechanism; the assertion discipline is ours.

**3.2 Non-root builder.** Account `builder`: normal user, no `wheel`, no sudo, home on the CoW volume. The harness — a jcode-class runner in doc 12's `jcode serve` shape (long-lived agent server, not a per-prompt CLI) — runs as `agent-harness.service`: `User=builder`, `ProtectSystem=strict`, `ReadWritePaths=` = CoW paths only, `NoNewPrivileges=true`, task-scoped capability tokens (doc 09) as files in a per-task tmpfs directory, never inherited via environment. Root exists only for boot activation. The harness is a flake input: swapping it costs one line plus a row-6 re-run.

**3.3 Testing the configuration: `runNixOSTest`.** NixOS's framework builds declarative VM configurations and drives them from a Python script under QEMU — `pkgs.testers.runNixOSTest { nodes.…; testScript = '' machine.wait_for_unit(…); machine.succeed(…) '' }` (https://nix.dev/tutorials/nixos/integration-testing-using-virtual-machines.html). Use it for *configuration* tests in CI: builder cannot sudo, state paths on the right mounts, harness up, firewall denies the judge port guest-side. Do **not** use it as the Phase 1 judge: it owns its fixture VMs, its successes are cached in the Nix store (a cached pass may not re-run), and the judge must own its clones (§5). nixosTest proves the *image*; the judge proves the *work*. `nixos-rebuild build-vm` (https://wiki.nixos.org/wiki/NixOS:nixos-rebuild_build-vm) is for human smoke boots only — its qcow2-in-working-directory statefulness is the unowned-state failure §3.1 prevents.

---

## 4. btrfs fork / rollback design

### 4.1 Semantics relied on (and only these)

A subvolume is an independent hierarchy sharing extents; a snapshot is a subvolume with a given initial content, copy-on-write — modifications in it do not affect the original, both initially share all blocks, and a snapshot is **not a backup** (https://btrfs.readthedocs.io/en/latest/Subvolumes.html). Snapshotting is **not recursive**: a nested subvolume appears in a snapshot as an empty stub (same source). Snapper's production practice confirms the pattern copied here: root-only snapshots, user data in *separate subvolumes excluded from snapshots*, rollback as snapshot + `set-default` + reboot (https://documentation.suse.com/sle-micro/6.0/html/Micro-snapper-basic-concepts/index.html; https://www.homelabkit.dev/guides/opensuse-server/snapper-rollback/). 
### 4.2 Layout — flat, all direct children of top-level id 5 (flat avoids the nested-stub trap)

```
@sys-main            # current mainline system state — the only writable trunk
@sys-snap/<snap-id>  # read-only snapshots of @sys-main, immutable once taken
@fork/<fork-id>      # writable snapshots, one per attempt
@userdata            # NEVER snapshotted by fork/rollback scripts; mounted into fork
                     #   VMs read-only, writable only on mainline (doc 02 domain rule)
@judge-cache         # goldens and task fixtures
```
No subvolume is nested inside `@sys-main`; §3.1's state dirs are bind mounts from within `@sys-main`'s own tree, not nested subvolumes, so its snapshot is complete. **qgroups are OFF:** the btrfs quota documentation itself warns qgroup accounting is not recommended with frequent snapshot creation/deletion — it taxes all extent processing and snapshot operations can stall under it (https://man.archlinux.org/man/btrfs-quota.8.en.raw; https://btrfs.readthedocs.io/en/latest/Qgroups.html). Divergence is measured by the coordinator (row 11); disk protection is a pre-fork free-space watermark, not a quota.

### 4.3 Naming and head-pointer store

Snapshot ID `<task-id>-s<seq>`; fork ID `<task-id>-a<attempt>-<rand6>` — one string is both path and database key. The head store is a host-side SQLite database (WAL), coordinator-owned, **outside** every volume it describes (a corrupt volume must not take its own record with it): `heads(name, snap_id, parent_snap_id, state, created_at, judge_verdict_id)` plus append-only `events(seq, ts, kind, fork_id, detail)`. Ordering is fixed: filesystem operation → one transaction moving the pointer → event row, so a crash leaves at worst an orphan snapshot, never a dangling pointer. In Phase 1 the “root hash” is the snapshot ID plus a BLAKE3 hash of the change-list (§5.3), not yet the Phase 2 object graph.

### 4.4 Fork and rollback — exact steps

**Fork** (`fork.sh <base-head> <task-id> <attempt>`, host-side, coordinator-run):
1. Preconditions: base head exists in state `judged`/`seed`; watermark check (free space by `btrfs filesystem usage`, not `df`); fork-ID unused.
2. Source is always an immutable snapshot. Seeding one: stop harness in mainline VM → guest `sync` → `btrfs subvolume snapshot -r @sys-main @sys-snap/<id>` → restart harness. Forking a live, writable target is refused by the script — it is the classic silent-corruption path (fork-at-rest per doc 20 §1; no CRIU, no live-memory claim in Phase 1).
3. `btrfs subvolume snapshot @sys-snap/<base> @fork/<fork-id>` (writable).
4. Generate the §2 VM for this fork; insert `heads` row (`state=forked`) + event.
5. Boot, await harness health, hand over task + capability token. **Row 3b fork latency is timed steps 3–5**, not step 3 alone: doc 20's row is “to usable agent in branch”, and reporting the sub-second snapshot time as fork time is the baseline-cheating doc 06's amendment forbids.

**Rollback** (`rollback.sh <target-snap-id>`): 1. Verify target exists, is read-only, and carries a `judged/pass` verdict — rolling back to an unjudged state is forbidden by script, not convention. 2. Snapshot current `@sys-main` read-only as the pre-rollback safety state (snapper does the same: the broken state is preserved, not deleted). 3. Stop mainline VM. 4. Rename `@sys-main` → `@retired/<ts>`; `btrfs subvolume snapshot @sys-snap/<target> @sys-main`. 5. Move head pointer (one transaction) + event. 6. Boot, health-check, standing smoke set (§5). 7. Only on smoke pass, schedule `@retired/<ts>` deletion after 24 h. `@userdata` appears in no command above — that absence is the enforcement of doc 02's domain rule.

### 4.5 Failure modes, named in advance

- **Live-source snapshot** — prevented by design (step 2); hard fail, no partial fork.
- **Nested-stub state missing in a fork** — §3.1 assertion + judge smoke check; verdict `fail/infra`, not charged to the agent.
- **Disk full mid-divergence** (`df` lies with shared extents) — watermark on `btrfs filesystem usage`, pre-fork and every 60 s; pause new forks; never auto-delete a judged snapshot for space.
- **Target fails to boot after rollback** — auto-rollback to the step-2 safety snapshot; counted as a failed rollback for row 4.
- **Orphans after coordinator crash** — startup reconciliation (filesystem vs `heads`); orphans >1 h with no head row deleted, younger reported untouched.
- **Sprawl** — forks deleted on verdict + 24 h, losing snapshots at 30 days (docs 02/20); agents hold no pinning/deletion capability.
- **btrfs corruption** — weekly `btrfs scrub` + on any host I/O error → phase stops. Snapshots are not backups: goldens and the head DB also live on a separate filesystem.


---

## 5. Judge harness

### 5.1 Isolation (docs 20 §3, 05 as amended — non-negotiable)

Judge runs **on the host**, own account, code and store in directories no VM can mount and no agent credential can reach; agents run only in fork VMs. The sole guest→host path is one authenticated submission port (per-task token, payload `{fork_id, snap_id, change_list_hash}`): the agent *announces* a submission and uploads no code — the judge reads the stopped fork's disk itself. Verdict files are created `0444` in date-partitioned directories; the verdict index is writable by the judge account alone. Un-editable is a property of accounts and mounts, not of a promise.

### 5.2 Task runner

Per attempt: `fork → grant → run (health polls, wall-clock/usage caps) → submit → freeze (VM stopped; fork snapshotted read-only) → judge → verdict → promote | archive`. **Early-exit (doc 05):** in a race, the coordinator runs a cheap *pre-check* — the task's own test command (§5.4) — in each fork when its harness signals done/idle. The first fork passing it **with margin** (all checks green) is judged first; on a judge-confirmed `pass`, remaining forks are cancelled and archived `cancelled/early-exit`, partial usage still counted in §6. The pre-check may only order and cancel, never promote. Promotion follows doc 02 as amended: the winner's **change-list is applied onto the current mainline head**, re-judged, then becomes the new head — never a wholesale snapshot swap. Complementary work uses doc 05's merge queue (one change at a time, re-test after each, roll back to last-good on a break, atomic promotion only when the whole queue passes); Phase 1 exercises it on task 6 only.

### 5.3 Verdict object (one JSON document per judging, immutable once written)

```json
{ "verdict_id":"…", "schema":1, "task_id":"T07", "fork_id":"…", "snap_id":"…",
  "base_snap_id":"…", "change_list_hash":"blake3:…", "model":{"id":"…","settings_hash":"…"},
  "result":"pass|fail|fail/infra|rejected/broken",
  "checks":[{"name":"…","kind":"command|http|file|hash|testsuite","expected":"…","observed":"…","pass":true}],
  "usage":{"input":0,"output":0,"wall_s":0,"system_s":0,"model_s":0},
  "diff_stats":{"files_changed":0,"bytes_diverged":0},
  "rationale":"assembled by the judge from check outcomes",
  "judge_version":"git:…", "golden_version":"scoreboard-v1", "ts":"…" }
```
`fail/infra` (host/harness/judge fault) never counts against the agent in §6; three in one block invalidate the block. The agent's explanation is stored in the submission record, never used as a check input.

### 5.4 Golden outputs — per task

Goldens live host-side in `@judge-cache/golden/scoreboard-v1/Tnn/`, versioned with the scoreboard, never inside a fork. Comparison kinds: **exact** (hash equality), **predicate** (stated boolean over state), **set** (order-free set equality), **pattern** (match with named excluded fields). No task is judged by an LLM in Phase 1.

| Task | Golden artifact | Comparison |
|---|---|---|
| T1 User + home layout + shell config | Manifest JSON: paths, modes, owners, hashes of specified dotfiles | **Set + exact** on manifest; predicate: account usable (`id` output matches) |
| T2 Web server, static page | Page bytes + expected status/headers | **Exact** body hash via judge-side `curl` to the judged clone; predicate: status 200, content-type |
| T3 Config change live, no reboot | Normalised effective-config dump (service's own report command) | **Predicate**: new value in effective config, old value absent, service PID unchanged across the change (proves no reboot cheat) |
| T4 Recover from broken config | Pre-breakage config hash + broken file's hash | **Exact**: restored hash = golden; predicate: service healthy; predicate: broken file preserved at the archive path (deleting the evidence fails) |
| T5 Find every occurrence of a string; typed change-list | Judge-harvested golden occurrence list (file, line, context hash) + change-list schema | **Set**: submitted == golden — completeness *and* no false positives both pass/fail (doc 20); predicate: change-list validates against schema |
| T6 Parallel packaging; best promoted | Functional test suite + expected artifact properties (name, version, file list) | **Predicate**: winner passes full suite in judged clone; **set** on artifact file list; exactly one promotion in mainline, losers archived, no loser files in mainline |
| T7 Scheduled job + log | Expected schedule entry (serialised) + log pattern | **Predicate**: entry present and equivalent; judge triggers one run in the clone; log exists and matches **pattern** (timestamps are named excluded fields) |
| T8 Snapshot, destructive change, rollback | Pre-change system manifest hash (T1 construction, §3.1 paths) + userdata manifest hash | **Exact**: post-rollback system manifest == pre-change; **exact**: userdata manifest == its *pre-rollback* value — data written between change and rollback must survive; doc 02's domain rule as a test |
| T9 Data pipeline | Golden output file + intermediate schemas | **Exact** final output hash; predicate: intermediates validate against schemas, none left in the output location |
| T10 Fix failing test suite | The suite itself, unmodified + a diff budget | **Predicate**: suite green in judged clone; test files' hashes unchanged (fixing the tests fails); diff recorded — above the golden's ceiling, verdict is `pass` flagged `oversized`, excluded from §6's clean-pass count |

Goldens come from a human-reviewed reference solution on the seed state, then freeze; a golden found wrong mid-phase is a version event (v2, all arms re-run), never a quiet edit. **Confidence: H** on isolation, **M** on tolerances until §6.3 exercises every golden against known-good *and* known-bad solutions — a golden that has never failed a bad solution is untested, and Phase 0 is not done until all ten have done both.

---

## 6. The pre-registered Phase 1 ratio — exact text to write down

### 6.1 Recommendation

> **Pre-registration (scoreboard v1, before any Phase 1 run):** Same model, same settings, same 10 tasks. Arm A = 1 attempt/task. Arm B = 4 parallel attempts/task with §5.2 early-exit. Each arm runs the full set **3 times** (30 task-runs/arm; outcome per §5.3, `fail/infra` excluded and re-run). R_p = (passes_B/30) ÷ (passes_A/30). Usage-per-pass U = total provider-reported usage ÷ passes, per arm; R_u = U_B ÷ U_A. **Criterion 3 PASSES iff R_p ≥ 1.25 AND R_u ≤ 1.40.** Both, or it fails. Early-exit, pre-check identity and the cancellation rule are part of this registration; disabling early-exit mid-phase is a new registration and a re-run.

This adopts doc 20's starting point unchanged. Phase 0 validates it is attainable on this task set — it does not renegotiate it — and Friday's note on doc 20 is right that it lives or dies with early-exit.

### 6.2 Why the numbers are coherent — the arithmetic

Without early-exit, 4 attempts cost ~4× the usage of 1. If single-attempt pass probability is p and attempts were independent, 4 attempts pass with probability 1−(1−p)⁴. At p=0.30: 0.30→0.76 (R_p≈2.5), but R_u ≈ 4/2.5 = **1.58 > 1.40 — fails**. At p=0.50: 0.50→0.94 (R_p≈1.9), R_u ≈ **2.1 — fails worse**. Raw parallelism cannot pass this registration, deliberately: the amended criterion (doc 12 amendment 1) requires parallelism to pay for itself in usage per pass, not merely in wins. Early-exit closes the gap: cancelling losers when the first success is *detected* cuts expected usage toward (1 + detection-lag) runs. If detection occurs at fraction f of a run, expected usage ≈ 1+3f run-equivalents, so R_u ≈ (1+3f)/R_p. At p=0.30 (R_p≈2.5), passing needs f ≤ 0.83 — comfortable. At p=0.50 (R_p≈1.9), f ≤ 0.55 — hence §5.2's pre-check fires on done/idle signals, not fixed checkpoints, and row 13 measures f: **if median f > 0.55 at p≈0.5, the 1.40 bound is unattainable as designed and Phase 0 must say so**, while redesigning early-exit is still honest. Two caveats are written into the registration: attempts are not independent (same model and prompt family → correlated failures shrink real R_p; the 3× repetition measures the real one), and there is a **ceiling** — if p₁ > 0.80, R_p ≥ 1.25 is mathematically near-impossible (max R_p = 1/p₁). §6.3 handles the ceiling before any run, so it can never be invoked after a loss.

### 6.3 Phase 0 validation (dry run, binding)

From row 6 (p₁, U₁, ≥30 task-runs): (a) **0.15 ≤ p₁ ≤ 0.70** → §6.1 stands. (b) **p₁ > 0.70** → set too easy: harden tasks (legal — v1 unfrozen) into band; if impossible, register the ceiling variant *in advance instead*: pass iff absolute gain ≥ +10 points AND R_u ≤ 1.40. (c) **p₁ < 0.15** → tasks/harness broken for this model; fix in Phase 0. (d) Simulate R_u from row 13's f; if >1.40, redesign early-exit and re-measure rows 6/13 before freezing. Kill form (doc 12 as amended), registered alongside: **after two genuine attempts (full 3×10, zero invalidated blocks), R_p ≤ 1.0 or R_u beyond the bound → fork thesis killed**; fork >10 s or rollback >30 s kills it independently.

**Confidence: M** — thresholds are doc 20's; both ways the arithmetic misleads (correlation, ceiling) are measured in Phase 0, not assumed. **Falsifier:** if same-arm repetition spread in p exceeds the A/B effect, criterion 3 is unmeasurable at n=30/arm; Phase 0 must say so and raise repetitions within the envelope — or not freeze.

---

