# MP-04 — Desktop & Compositor

> **Status:** Research decision document. Authority: doc 00 wins; doc 08's amendment (oversight is a workspace *inside* doc 16's desktop); doc 19 G0 arbitration; doc 20 §6. No money figures. Every load-bearing claim carries a URL, primary sources first.

## 0. Decisions at a glance

| # | Question | Decision |
|---|---|---|
| 1 | Reference refresh rate | **144 Hz is the reference; 60 Hz gets a separate, weaker, honestly-labelled row.** Never one number for both. |
| 2 | Compositor base | **Smithay (Rust), pinned release, own scene graph and policy.** Not wlroots, not a Hyprland fork, not fresh. |
| 3 | Takeover key | **Both, layered:** any human input on an object is takeover (the law); one global spring-loaded chord for task takeover; per-window affordance as the mouse path. |
| 4 | Viewing = possession? | **No. Viewing is a soft claim, touching is possession.** AI acts on viewed objects only reversibly, visibly, pre-emptibly. |
| 5 | Semantic interface | **Private versioned contract now; public standard only after two external implementations exist.** |
| 6 | Config | **Typed object as truth, with a lossless, diffable, round-trippable text projection** — dotfiles ergonomics, typed semantics. |
| 7a | Silent-merge threshold | Significance score (scope × irreversibility × permission delta); auto-tightening one-way, rate-limited, announced. |
| 7b | Approval-sheet personalisation | Layout, order, decision zone **never** personalisable; only density, language level, pre-fetch depth. |
| 7c | Permission-undo | **Stronger than data-undo:** hold-to-confirm + exercised-effects disclosure; re-grant is a fresh grant. |
| 7d | 2-second glance at scale | Survives only by **compression to three signals**; the timeline river is not the glance surface. |
| 8 | Guest windows | **Wayland proxying over virtio-gpu cross-domain (Sommelier/WSLg pattern), zero-copy dmabuf; XWayland in-guest; guest windows are scene-graph nodes with a guest flag.** |
| 9 | Accessibility | **AT-SPI2 bridge for compatibility from day one; Newton/AccessKit-style push architecture as the native target.** Do not design a third a11y stack. |

---

## 1. Reference refresh rate and the latency budget

### Evidence

The best public end-to-end Linux measurement is Marco Nett's click2photon work: a 1,000 Hz USB HID device plus panel photodiode, 300 clicks per configuration, on a 500 Hz QD-OLED. Medians land between 4.21 ms and 4.93 ms; X11 beats native Wayland by only 0.14–0.22 ms; VRR *reduces* latency by 0.26–0.45 ms; XWayland is the largest penalty measured, +3.13 ms over native Wayland (8.06 vs 4.93 ms) (https://marco-nett.de/blog/measuring-input-latency-on-linux-x11-vs-wayland-vrr-dxvk/). Caution: it is a *game* with direct scanout, not a composited typing echo, and its panel removes the refresh-quantisation term that dominates real desktops — it bounds stack cost, not the desktop number. Doc 16's "Hyprland ~8–15 ms" remains plausible but is currently an assertion, not a camera measurement.

The refresh term is arithmetic: frame interval is 1,000/Hz — 16.67 ms at 60 Hz, 8.33 ms at 120 Hz, 6.94 ms at 144 Hz (https://techcalcu.com/guides/60hz-vs-144hz/). Random-arriving input waits on average half an interval, up to a full interval worst case. A 60 Hz panel therefore *cannot* deliver a 144 Hz distribution: the floor differs by ~9.7 ms, and typical end-to-end figures move from ~10–15 ms (144 Hz) to ~23–30 ms (60 Hz) class. LDAT-class methodology (photosensor at panel centre, click-to-half-transition) is the accepted way to separate display lag from system lag, and every scoreboard number must state which quantity it reports (https://www.igorslab.de/en/aoc-agon-pro-ag276qsg2-review-g-sync-pulsar-oled-esports/3/).

### Decision

**The frozen target's panel is 240 Hz (MP-07 §2); the scoreboard reference row is 144 Hz**, and every latency row is published *per rate* — 240, 144, 120, and 60 Hz as separate rows with separate targets. At 60 Hz the honest promise is relative: "within one frame of Hyprland on the same 60 Hz panel" — never an absolute figure borrowed from the 144 Hz row. VRR is on by default (measured benefit). Direct scanout for fullscreen is mandatory; XWayland's +3.13 ms is charged to guest/X11 rows, never hidden in native rows.

**Confidence: High** on the arithmetic; **Medium** on doc 16's baseline until Phase 0 measures it on the reference machine.
**Falsifier:** reference-hardware LDAT measurement showing 60 Hz typing echo within 2 ms of the 144 Hz median would collapse the rows — physics says it will not happen.

### The input-path latency budget (144 Hz reference, native editor, typing echo)

| Stage | Budget (median) | Budget (p99) | Notes |
|---|---|---|---|
| Device + USB poll (1,000 Hz HID) | 0.5 ms | 1.0 ms | 125 Hz office devices add up to 8 ms; out of reference spec |
| Kernel input → compositor (evdev/libinput, P0 per doc 19) | 0.3 ms | 0.8 ms | No batching on the key path |
| Compositor dispatch + scene update | 0.4 ms | 1.0 ms | Includes takeover check (§3); O(focused subtree), not O(scene) |
| Client render (editor echo) | 1.5 ms | 3.0 ms | Frame-callback paced; damage-only redraw |
| Composition (G0 slice, damage-limited) | 0.8 ms | 1.5 ms | Full-screen recomposition per keystroke is a bug |
| Scanout wait (144 Hz quantisation) | 3.5 ms avg | 6.9 ms | At 60 Hz: 8.3 avg / 16.7 worst |
| Panel processing + response (half-transition) | 1.5 ms | 3.0 ms | Panel-dependent; LDAT convention |
| **Total** | **≈8.5 ms** | **≈17 ms** | Matches doc 16's 8–15 ms at the median; p99 is refresh-dominated |

Structural lesson: at 144 Hz the compositor+client stages (~3 ms) are *smaller* than the refresh term, so effort goes first to not missing frames (a miss costs a full interval: +6.9 ms at 144 Hz, +16.7 ms at 60 Hz), second to damage-limited composition. At 60 Hz no software rescues the row — why the rows are separate.

---

## 2. Compositor base: Smithay

### Evidence

**Smithay** is a native-Rust toolkit — DRM/KMS, libinput, libseat, GLES/pixman renderers — proven by two shipping compositors: cosmic-comp (COSMIC 1.0, December 2025, per-workspace tiling *and* floating as native modes: https://www.fosslinux.com/162319/cosmic-desktop-what-it-is-should-you-switch.htm) and niri. Xfce's xfwl4 independently chose Smithay over wlroots for protocol coverage, deep pipeline customisation, and Rust crash-safety in a component whose crash kills the session (https://lwn.net/Articles/1056208/). The honest gap: Smithay 0.7's coverage is incomplete (e.g. no wlr-output-management) and master moves — hence pinning to a released tag (https://git.osterman.co/west17m/wayflux/-/blob/main/docs/adr/0001-smithay-over-wlroots.md).

**wlroots** is the most battle-tested C library (Sway, labwc, Wayfire), but its Rust bindings are unmaintained, it makes fast breaking API changes, and building on it from Rust yields "a C project with a Rust veneer" (same ADR) — contradicting doc 20's Rust decision at the foundation layer. **Hyprland's stack** (Aquamarine + in-house C++, which replaced wlroots in 0.42: https://linuxiac.com/hyprland-completes-independence-from-wlroots/) is the feel benchmark, not a substrate: C++, and its state model is windows-for-a-human with no typed object graph — forking it inherits the bolt-on problem doc 00 exists to kill. **Fresh** (raw wayland-server + DRM) was rejected by every evaluator as multi-year orthogonal work.

### Decision

**Build on Smithay, pinned to a released version, upgraded deliberately (never tracking master).** We accept Smithay's gaps as *our* roadmap items (output-management, any missing staging protocols) rather than accepting wlroots' language mismatch or Hyprland's state model. COSMIC is the existence proof that Smithay carries a Fedora-class desktop with tiling+floating; niri is the proof it carries an opinionated tiling model — our policy layer is therefore plausible on this base.

**Scene-graph shape (concrete spec).** One authoritative tree, owned by the compositor, which *is* the desktop projection of doc 02's object graph:

```
Output → Workspace → LayoutNode (tile-tree | floating-layer)
                    → WindowNode { surface (native | guest | xwayland),
                                    object-id, actor-presence, a11y-node-ref }
                    → OverlayNode (activity cards, highlights, approval sheets)
                    → CursorNode / DragNode (human-only; the AI has no node here)
```

Rules: (a) every WindowNode carries the typed object-id it projects, so AI semantic operations and human spatial operations resolve to the same node — doc 16's "one state, two drivers" made structural; (b) layout is a *policy object* over the tree (tiling, floating, overview are interchangeable policies writing transforms, never separate window managers); (c) damage is per-node, composition walks only damaged subtrees; (d) the AI reads the tree as typed state, never a framebuffer (doc 19 §3); (e) guest windows carry `surface=guest` plus a visible frame attribute (§8).

**Confidence: High.** **Falsifier:** if a Phase 4 Smithay prototype cannot hold the §1 p99 budget under doc 19's mixed G0/G1/G2 load while a wlroots prototype can, the decision reopens — language cost stated, not waved away.

---

## 3. Takeover key: both, layered — and the real takeover is not a key

### Evidence

Tiling-WM practice makes the *global chord* the muscle-memory surface: Hyprland/Sway/i3 bind operations to Super used modelessly — held, fired, nothing latches. Hyprland submaps show the opposite failure: with no automatic exit, "Hyprland will just stay on the current submap" (https://labs.phundrak.com/phundrak/config.phundrak.com/src/commit/d9a7e58f1e6c2db6a004b3b71c5855d8e96c1b9f/docs/hyprland.org). Mode-error research explains why: a mode error is a *design* failure where the same action means different things by a mode the user does not perceive; Sellen, Kurtenbach & Buxton (1992) found *kinesthetic, user-maintained* state (a non-latching pedal) beats visual indicators (https://www.billbuxton.com/ModeErrors.html). Sarter & Woods extended this to supervisory control — proliferating automation modes without mode awareness creates new errors in exactly doc 08's setting (https://www.researchgate.net/publication/258138719_How_in_the_World_Did_We_Ever_Get_into_That_Mode_Mode_Error_and_Awareness_in_Supervisory_Control).

### Decision

Three layers, in priority order:

1. **The law (no key):** any human input on an object the AI is operating on *is* takeover of that object — the AI yields within one frame (doc 16). Spring-loaded by construction; there is no "AI mode" to exit.
2. **The global chord:** Super held + click on an activity card (Super+Esc keyboard-only) takes over the *task* on the focused window/card. An action, not a mode — it fires once, nothing to forget to exit. Taught by placement, not tutorial: the first time the AI acts visibly, its card shows the chord on its face, once, in context.
3. **The per-window affordance:** clicking a window's AI-presence marker does the same for mouse users — discoverable, slower, never the only path.

Rejected: a latching "supervisor mode" key (mode-error evidence) and per-window-only takeover (undiscoverable under pressure).

**Confidence: High.** **Falsifier:** if ≥20% of users in handover testing attempt takeover via an unbuilt path, or mode-confusion incidents appear around the chord, the teaching layer is redesigned — not the law.

---

## 4. Viewing is not possession

### Evidence

Production collaborative systems converged: **presence is signal, not lock.** Google Docs uses operational transformation with a central sequencer — nobody locks; presence (cursors, selections) is ephemeral, never persisted (https://www.tylercrosse.com/ideas/2026/real-time-collaboration-contention/). Figma is server-ordered last-writer-wins *per property*: conflicts exist only when two writers touch the same property of the same object simultaneously, which visible presence makes rare (https://codevizag.com/blog/how-figma-multiplayer-editing-works). Hard locking was abandoned industry-wide: it kills the collaboration and lock races remain anyway. The transferable principle is *granularity* — shrink the unit of conflict and make presence visible, and collisions become rare and cheap.

### Decision

A three-state claim model per object, enforced in the compositor/store, not by politeness:

- **Touched this session: possession.** The AI does not modify it without asking (doc 16's hard boundary; it stands).
- **Viewed, untouched: soft claim.** The AI may act if the operation is reversible (per doc 16's native-app contract), the change is rendered *located* with the actor marker, and human input pre-empts mid-operation (§3). Plus a 500 ms debounce after an object enters the viewport — the human may be about to touch it — against doc 16's startle failure.
- **Not viewed: no claim.** Normal rules (§7a).

Conflicts resolve Figma-style, per-property, with the human winning ties *by construction*: concurrent AI writes to a human-written property are parked as dual-edit conflict objects (doc 18/20), never silently overwritten.

**Confidence: High** that viewing ≠ possession; **Medium** on the 500 ms constant (tune by startle-rate).
**Falsifier:** if field data shows soft-claim actions on viewed objects experienced as violations at touched-object rates, viewing is promoted to possession and the AI's ambient usefulness re-priced openly.

---

## 5. Semantic interface: private contract now, public standard later

### Evidence

wayland-protocols runs a three-phase pipeline (development → staging → stable) with governance gates before staging, and its own history records that "very few protocols are ever declared stable" under the old unstable regime — the burden forced a process redesign (`unstable/` → `staging/`) (https://chromium.googlesource.com/external/anongit.freedesktop.org/git/wayland/wayland-protocols/+/08d1c7276d41379acfea353b5c739b72d51827e2). AT-SPI is the darker version: early-2000s design, CORBA→D-Bus port in 2008, then a decade under-resourced — slow, pre-Wayland, pre-sandbox, now being replaced rather than repaired (https://lwn.net/Articles/971541/). A standard published too early freezes the *first* design as someone else's legacy; a contract kept private forever fragments the ecosystem. Both failure modes are real; sequencing is the answer.

### Decision

**Phase 4 ships the semantic interface as a private, versioned platform contract** (typed schemas, version negotiation, old versions honoured). Publication is a *gate, not a date*: a subset becomes a public standard (staging-style protocol + public schema registry) only when (a) the desktop has passed doc 12's voluntary-use trial, and (b) **two implementations not written by us** exist against the draft. Until then third parties target the guest (doc 00's day-one answer). One exception is public from day one: the *accessibility* interface (§9) — a11y must never be a private contract.

**Confidence: High.** **Falsifier:** external implementations attempted and blocked before the gate would justify accelerating publication; no external demand by the gate means it stays private and the ecosystem claim is dropped.

---

## 6. Typed config vs dotfiles: typed truth, text face

### Evidence

Hyprland culture is the demand signal: forkable plain-text configs, shared as dotfiles, diffable in git. Nix/Home Manager shows what declarative config buys and costs. It buys *generations*: every switch remains intact and rollback is byte-identical restoration, not a script's best effort (https://al.afrani.id/2026/07/14/two-years-home-manager/). It costs hand-editability: managed files pass through an immutable store, so a tweak needs a rebuild unless the user uses out-of-store symlinks — which silently surrender rollback for that file (https://www.draven.garden/en/books/nixos-for-engineers/11-home-manager/). Ownability decomposes into readable, diffable, versionable, hand-editable, reversible. Nix delivers four and fumbles hand-editing; a pure typed store delivers reversibility and AI-inspectability and fumbles the rest.

### Decision

**The typed config object (doc 16) is the source of truth; it has a canonical text projection with three guaranteed properties:**

1. **Round-trip:** export → hand-edit → import yields the same object. No setting exists that the projection cannot express.
2. **Diff-native:** line-stable projection (sorted keys, one setting per line) so git diffs of a shared "rice" are meaningful; a dotfiles-style repo of projections is a supported workflow — Hyprland's sharing culture, without its format as semantics.
3. **Generationed:** every applied change creates a generation with one-command rollback — the Home Manager property users cite as why they stay.

The AI works on the typed object; the human may live entirely in the text face. A hand-edit/AI-proposal conflict is a dual-edit conflict object (§4), never a silent overwrite.

**Confidence: Medium-High** (round-trip fidelity must be CI-enforced or the projection rots into a subset).
**Falsifier:** if round-trip coverage of shipped settings falls below 100% for two consecutive releases, the projection is demoted to export-only and the ownability claim withdrawn.

---

## 7. Doc 08's four open questions

### 7a. Silent-merge significance threshold + auto-tightening

**Evidence.** Acceptance falls with *repeated, low-information* alerts and work complexity — in Ancker et al.'s cohort, each additional reminder per encounter cut acceptance by ~30%, each 5-point rise in repeated reminders by ~10% (https://pubmed.ncbi.nlm.nih.gov/28395667/). Access-review research operationalises rubber-stamping: median decision latency under ~5 s on material items, ~100% approval over ≥50 items, burst approvals (https://nhimg.org/access-review-rubber-stamping-guide). Doc 08 fixes the *shape* (scope + permissions + reversibility, never usage); open are the default and the dynamics.

**Decision.** Significance is a scored tuple: `blast-radius (objects touched, weighted by user-data adjacency) × irreversibility (0 = one-gesture undo, 1 = undo-with-rerun, 2 = irreversible) × permission-delta (0 = none, 2 = any grant)`. Silent merge requires **zero on irreversibility and permission-delta, and blast-radius below a published cap** — any permission change or irreversible step always surfaces. The cap is frozen in Phase 0 by dry-running doc 20's 10 tasks. **Auto-tightening: yes, one-way and loud.** A regretted approval (undone within 7 days) lowers the silent cap for that *class* by one step, and the tightening is itself a briefing event ("photo re-indexing no longer merges silently — you undid one"). The system never loosens a threshold itself. Rate limit: one auto-tightening per class per week, so a bad day cannot ratchet the system into approval spam.

**Confidence: Medium-High.** **Falsifier:** if the weekly report shows pushes rising above doc 08's ≤3/day budget *because of* tightening, or silent merges producing regretted outcomes above 2%, the auto-tightening is disabled and thresholds become static human-set values.

### 7b. Approval-sheet personalisation limits

**Evidence.** Rubber-stamping's second cause (after volume) is *missing or variable context*: reviewers cannot judge what they cannot parse, and changing layouts train position pattern-matching instead of reading (https://regulayer.com/research-human-approval-cost-ai-agents). Doc 08's sheet defends by *invariance* — a fixed layout the human parses reliably, where deviation is itself a signal. Personalisation that moves or re-words decision-zone elements destroys that signal and opens a fooling vector: a restyled sheet can make a permission grant look routine.

**Decision.** **Frozen:** element order, decision-zone wording, the permission block's position and styling, the blind-spots line. A sheet deviating from the canonical layout fails rendering — it does not render "creatively." **Personalisable:** density, font size, commentary-zone language level (never the decision zone), pre-fetch depth, input method. Themes restyle chrome *outside* the sheet only; the sheet's interior is compositor-drawn, like the guest frame (§8).

**Confidence: High.** **Falsifier:** usability evidence that a frozen layout measurably excludes a user class (e.g. a specific accessibility need) — the remedy is a second canonical layout, versioned and equally frozen, never per-user free personalisation.

### 7c. Permission-undo confirmation strength

**Evidence.** The two undos are asymmetric: data undo restores a state; permission undo *cannot un-exercise* the grant — access already used (files read, calls made) has happened in the world, and doc 20's invariant makes mainline external effects real once approved. Access review treats grants as the high-consequence class because exercised access approved in bulk is the dominant failure (https://nhimg.org/access-review-rubber-stamping-guide).

**Decision.** **Permission-undo is stronger than data-undo:** (1) hold-to-confirm, where low-blast-radius data-undo is one tap; (2) the sheet must state *what was exercised under the grant* — accesses, by which task, whether any left the machine — from the capability log, not agent prose; if the log cannot answer, "exercise history unavailable" appears as a decision-zone blind spot; (3) re-granting after an undo is a **fresh grant flow**, never a restore — no undo-of-undo for permissions. Data-undo keeps doc 08's semantics.

**Confidence: High.** **Falsifier:** none plausible for the asymmetry; the disclosure depends on capability-log completeness — if the log cannot be made complete, grants shrink in scope/duration until it can.

### 7d. The 2-second glance at scale

**Evidence.** Dashboard research is blunt: a dashboard is the most important information "consolidated on a single screen so it can be monitored *at a glance*" (Few), and decision quality *declines* past a modest load — dozens of indicators exceed working memory (https://modqu.com/articles/intelligence/dashboards-that-inform-decisions-rather-than-decorate-them/dashboards-that-inform-decisions-rather-than-decorate-them.pdf). Situation-awareness design (Endsley, via Few: http://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf) requires perception → comprehension → projection, which a river of hundreds of cards cannot support: the glance then measures scroll position, not system state. Alert fatigue (§7a) supplies the dynamic — undifferentiated items train the user to stop looking.

**Decision.** **The glance survives only by demoting the timeline.** The glance surface is exactly three signals — health, open-decision count, scoreboard-vs-yesterday sparkline (doc 08 places these on top; this decision forbids a fourth). Everything else is compression with a contract: concurrent tasks collapse into aggregates ("14 running, 1 needs you, 0 failed") from structured state, each expandable to the raw record in one tap (doc 08's summariser-trust rule). The glance test is re-specified at scale: with 50 synthetic concurrent tasks, ≥90% of users in 2 seconds state health and whether anything needs them — plus a second, published row: *how many* need them.

**Confidence: Medium-High.** **Falsifier:** first-row glance failure at scale after two compression iterations kills "timeline as home"; the three-signal view becomes home, the river drill-down only.

---

## 8. Guest-window integration

### Evidence

Two production architectures agree on the shape. **WSLg** (primary source): a Weston compositor *inside* the guest remotes *individual windows*, not a desktop, via RDP RAIL/VAIL — VAIL sharing memory across the VM boundary instead of copying pixels; XWayland runs inside the guest, so the host only speaks Wayland (https://devblogs.microsoft.com/commandline/wslg-architecture). **Sommelier/ChromeOS**: a proxy Wayland compositor in the guest forwards protocol to the host compositor (Exo) over a virtio-gpu cross-domain channel, sharing framebuffers via virtio-gpu for zero-copy host composition, and runs rootless XWayland in the guest (https://book.crosvm.dev/print.html; https://www.chromium.org/chromium-os/developer-library/guides/containers/containers-and-vms/). The honest caveat is Asahi/muvm: Sommelier is ChromeOS-shaped, complex C, and its native Wayland proxying was "too broken to be usable" in their attempt — they shipped X11-only (https://asahilinux.org/2024/12/muvm-x11-bridging/). Upstream, virtio-gpu cross-domain work still continues on sharing guest SHM buffers as host dmabufs without per-update copies (https://lore.kernel.org/all/20260903021442.423274-2-val@invisiblethingslab.com/).

### Decision

Adopt the pattern, not the code:

1. **A Rust Wayland proxy in the guest** terminates guest Wayland clients, forwards protocol over the **virtio-gpu cross-domain channel**, and passes buffers as host dmabufs (udmabuf/host-visible blob path) for zero-copy host composition. Per-window from the start — no guest-desktop-in-a-window mode (doc 16 forbids the exile shape).
2. **XWayland runs inside the guest**, rootless, proxy-managed: X11's +3.13 ms and its security model stay guest-side; the host never speaks X.
3. **On the host, a guest window is a WindowNode** (§2) with `surface=guest`, a compositor-drawn guest frame tint, full tiling/floating/switcher participation, and *no* semantic interface and *no* undo guarantee — the tint is the honest signal of that difference. Clipboard, drag-and-drop, and file-open cross via portal-style brokers, never shared-everything defaults.
4. **Fallback is declared:** if cross-domain dmabuf sharing is unavailable, the proxy falls back to SHM copy and guest scoreboard rows are re-labelled with the copy cost — the muvm lesson is that a labelled slow path beats a pretend fast path.

**Confidence: Medium-High** on the architecture (two production precedents); **Medium** on zero-copy SHM, still landing upstream.
**Falsifier:** if the Phase 4 proxy cannot sustain 60 fps guest updates within one extra frame over native, the per-window claim dies; fallback is a single guest output surface, labelled degraded, while the proxy is fixed.

---

## 9. Accessibility: AT-SPI2 bridge now, Newton-shaped native later

### Evidence

AT-SPI2 (§5): chatty IPC (a round trip per query — a screen reader can stall while the app is fine for sighted users), no sandbox model, an a11y bus where any client can observe or inject input, and global-coordinate assumptions Wayland breaks (https://wiki.gnome.org/Projects(2f)GTK(2f)Accessibility.html). GNOME's funded response is Newton: apps *push* serialised a11y trees to the compositor via a new Wayland protocol, the compositor is the source of truth synced with visual state, built on AccessKit (Rust, cross-platform) (https://blogs.gnome.org/tbernard/category/development/; https://lwn.net/Articles/971541/).

### Decision

**Two tracks, no third stack.** (a) *Compatibility:* an AT-SPI2 bridge from day one, so Orca and the existing AT ecosystem work against native apps — imperfect (chatty, trusted-model) but present; an OS whose a11y arrives "later" has decided who its users are. Guest apps keep in-guest AT-SPI, bridged at the proxy (§8) for focus/window events only. (b) *Native target:* adopt Newton/AccessKit — push-model tree updates through the compositor — tracking upstream finalisation (§5's exception). The scene graph's per-WindowNode a11y reference makes the a11y tree a projection of the same state the AI reads: one shared model, and a11y testing doubles as semantic-interface testing.

**Confidence: Medium-High.** **Falsifier:** if Newton's protocols stall unfinalised for a full release cycle, ship the push-model design as our platform contract anyway, keeping the AT-SPI2 bridge as the interop surface.

---

## 10. Consolidated compositor specification

- **Base:** Smithay (pinned release), Rust; layout policies as interchangeable objects over one scene graph (§2).
- **Protocols:** core + xdg stable; staging protocols adopted individually with a named owner; XWayland *not* hosted (guest-side only, §8).
- **Input:** libinput via Smithay, key path unbatched, takeover check in dispatch (§3); input never queued behind AI operations — enforced architecturally (the AI holds no input grab, ever), measured by doc 16's takeover row.
- **Render:** GLES, damage-per-node, direct scanout for fullscreen, VRR default-on, G0 slice per doc 19.
- **Latency:** §1 budget is the contract; Phase 0 measures it with a photodiode/LDAT-class rig at 144/120/60 Hz and publishes all three rows.
- **Config:** typed object + round-trippable text projection + generations (§6).
- **Oversight:** compositor-drawn approval sheets/activity cards, frozen layout (§7b); timeline is a workspace, not a mode (§7d).
- **A11y:** AT-SPI2 bridge + AccessKit push tree (§9).

*End of MP-04.*
