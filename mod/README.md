# Burnout Paradise VR

> ### ⏸️ Paused (2026-11-04)
>
> **Paused for now**, so that a few other games get all the time.
>
> Work on this project is paused. Everything here stays as it was for anyone who wants to read it.

A VR conversion mod for **Burnout Paradise Remastered** (2018 remaster of the
2008 original, Criterion Games / Stellar Entertainment) — the goal is
cockpit-view racing with real head tracking, not a flat screen bolted into a
headset.

> **Status when paused: nothing playable released.** Our add-on runs inside the game and
> draws the picture for each eye from its own position; the last work made the headlights right in
> each eye at night. Not in a headset yet.

## What this will be

Burnout Paradise runs on Criterion's own proprietary in-house engine — not
licensed RenderWare, despite Criterion's earlier RenderWare-era history; this
is a distinct, later in-house engine. How the VR conversion is built is in the
engine research. As with our other conversions, the
playable mod is almost the by-product — the real goal is the knowledge
gained on the way there, written down and shared so anyone can do the same
for any game. See the
[engine dossier](../engine-research/)
and the cross-engine
[flat-to-VR library](https://github.com/TefMeister/flat-to-vr-cross-engine-research).

Driving games carry an extra motion-sickness risk beyond the usual VR
concerns — a mismatch between visual motion and vestibular sense is
especially pronounced at racing speeds — so comfort options will be a first-
class concern here, not an afterthought.

## What you will need

- Your own legitimate copy of **Burnout Paradise Remastered** (this mod
  contains **no** game files).
- A PC VR headset (target runtime to be decided during engine research).

## The folders for Burnout Paradise VR

Everything for this game lives in one repository, one folder per job — so you
always know where to look. You are in **`mod/`**.

| Folder | What lives here |
| --- | --- |
| **`mod/`** ← you are here | The mod itself — the VR conversion (cockpit-view stereo rendering + head tracking). |
| [`dev-archive/`](../dev-archive/) | Full development history — snapshots, probes, dead ends, raw recon. |
| [`modding-notes/`](../modding-notes/) | Readable field notes / progress ledger. |
| [staging/burnout-paradise-vr](https://github.com/TefMeister/staging/tree/main/burnout-paradise-vr) 🔒 | **Private** — unverified WIP builds, cross-machine handoff. |
| [`engine-research/`](../engine-research/) | Distilled engine reference (dossier) + reusable VR RE playbook. |
| [`external-research/`](../external-research/) | Ongoing public-research leads, gathered separately from hands-on modding work. |

## Credits, scope, and legality

Non-commercial fan project; requires an owned copy; redistributes no original
assets. We credit everyone whose work this builds on — see
[`CREDITS.md`](CREDITS.md) — and we honour correction/removal requests from
rights holders promptly.

## Contributing & policy

See [CONTRIBUTING.md](CONTRIBUTING.md) — how we credit and link sources, our
**study-everything-public but write-our-own-code** rule (we copy no one else's
source code or files, any license or price), the terms for reusing our work
(free, with credit), and how to request a correction or removal.
