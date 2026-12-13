# 00 — The Vision: North Star (Phantom, corrected 2026-12-13)

> **Status:** Canonical — the north star. Wins every conflict in this repo.

This document is the corrected north star for everything in this repo. It was written after the 12 proposals and the first external review, when Phantom clarified what he actually wants built. **Where any proposal conflicts with this document, this document wins.** The proposals are design material in service of this vision, not the vision itself.

## What this OS is

A general-purpose operating system with its own AI built into it — the best AI at its job, with self-learning capabilities — where **two first-class users share one machine and one state**:

1. **The human**, who uses the PC himself, manually: a real desktop, keyboard and mouse, normal applications, full control at all times.
2. **The OS's own AI**, which uses the same system **natively** — from inside the OS, through OS-level interfaces — not by looking at the screen and pretending to be a human.

This is not an OS built for any existing agent or assistant. It is not a runtime for Friday, and it is not a vehicle for someone's portfolio. It is a product in its own right: the OS itself, with its own AI inhabitant.

## The three reference points it must beat

Phantom named the competition explicitly:

- **Fedora** — the polished, stable, general-purpose Linux desktop. The bar for "a normal person can just use this."
- **Arch + Hyprland** — the fast, keyboard-driven, endlessly customisable power-user setup. The bar for speed and for how good manual control can feel.
- **MCP-style PC control** — today's way of letting an AI "use" a computer: an external agent taking screenshots, moving a mouse, pressing keys. The bar for AI task ability — and a low one.

The claim of this OS is to beat all three shapes at once: as comfortable for hands as the best human desktops, and natively operable by an AI in a way no screenshot-driver can match.

## Native use, defined

The difference between this OS and MCP PC control is the difference between living in a house and operating it by looking through the windows and pushing buttons with a stick.

- An MCP controller sees pixels and emits mouse/keyboard events. It is slow (a screenshot and a model call per step), brittle (a moved window breaks it), and it fights the human for the one cursor.
- This OS's AI operates through **typed, semantic, OS-level interfaces**: it opens the document, not the app-then-the-menu-then-the-dialog; it asks the system for the window list, the file graph, the app state — and acts on them directly. It does not need the cursor, so it never steals it.
- The human and the AI work on **the same state at the same time**. The human sees what the AI is doing in human terms (the document changed, the setting moved, the task is half done), and the AI sees the human's actions the same way. Either can hand a task to the other mid-flight.
- **The human can always take over instantly.** Manual input is never queued behind an AI operation. The AI yields the moment hands touch the machine, and can say what it was in the middle of.

MCP may exist at the edges as a bridge for outside tools. It is never how the OS's own AI operates its own home.

## The self-learning AI

The built-in AI is not a fixed assistant shipped once and frozen. It **learns its job on the machine it lives on**:

- It learns the user's routines, applications, projects, and preferences — what "set up my workspace" means *here*, which files matter, how this human likes things done.
- It learns the machine itself: its hardware, its quirks, what is slow, what breaks, what works.
- Learned behaviour is **stored, inspectable, and reversible** — the user can see what the AI has learned, correct it, or roll it back. Learning that cannot be undone is not a feature; it is a liability. (This is where the forkable-state work in doc 02 earns its keep on the human side, not just the agent side.)
- "Best at its job" is therefore not a launch-day claim. It is a **measured trajectory**: the AI's task success rate, speed, and autonomy on this machine must improve over time, and the scoreboard (doc 06) gains a learning-curve row to prove it — day 1 vs day 30 vs day 90 on the same frozen task set.

What self-learning does **not** mean: retraining foundation-model weights on the user's machine, or behaviour that changes in ways the user cannot see. The learning lives in memory, skills, and procedures the system can show and the user can delete.

## What this changes in the proposals

- **README locked decisions 1–2 are superseded.** "Agent-primary, human as supervisor only" was Friday's framing, and Phantom corrected it: the human is a full manual user of a real desktop, *and* a supervisor of the AI when he chooses to be. Both, first-class, neither a degraded mode of the other.
- **Doc 08 is reframed, not discarded.** The supervisor experience (intent → watch → judge → approve/undo, the time-travel view) survives as the human's *oversight* mode. It is no longer the whole human side: alongside it there must be a desktop that stands comparison with Fedora and Hyprland on its own merits.
- **Doc 06 gains rows.** Beyond the existing scoreboard: AI native task success/speed vs an MCP-control baseline on identical tasks; human takeover latency; desktop parity checks (app availability, input latency); the learning curve above. Claude's Amdahl point from the forecast stands untouched — raw kernel speed still caps out around 1.1–1.7× on model-bound work, and nothing in this vision resurrects the 2×/3× wall-clock claims.
- **The Linux guest (docs 01, 04) matters more, not less.** The human's normal applications have to run, well, on day one — that is the guest's job — while native AI-operable applications and interfaces grow around it.

## What still stands

Forkable typed state with user data outside rollback (doc 02, as amended), the un-editable judge and the two resolution modes (doc 05, as amended), capability security with no ambient authority (doc 09), the capped roadmap and kill criteria (doc 12, as amended), and every fix from the external review (doc 13). Those were never the vision — they are machinery. This document is the vision they serve.

## The one-sentence test

For any future proposal, feature, or argument in this repo, ask: **does it make this a better computer for a human to use with his own hands, and a better home for an AI that operates it natively and keeps learning the job?** If it serves only one of the two users, or neither, it does not belong here.
