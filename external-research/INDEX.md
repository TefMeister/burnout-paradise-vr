# Research index

**Last `/gr` pass: 2026-12-23 — CHECK-IN.** Inbox empty. **NEW: someone else's VR mod exists**, MonsterDeadWood's BUrnOutPvr (head-tracked stereo, driving with VR controllers, cockpit with glass and mirrors; its own notes say not yet judged in a real headset). Watch-list drop left; this project was already parked.

_Previous: **Last `/gr` pass: 2026-11-14 (check-ins beside the Keeper's sweep of the same day) — CHECK-IN.** Inbox empty; one search found no Burnout Paradise VR mod (vorpX guide only). Nothing new._

_Previous: **Last `/gr` pass: 2026-11-07 (estate sweep) — CHECK-IN.** Inbox empty; one combined search found no Burnout Paradise VR mod (only a vorpX guide). Nothing new._

_Previous: **Last `/gr` pass: 2026-10-27 — CHECK-IN (inbox only).** Drained one /gs note: an off-vocabulary tag in the 2026-10-26 decomp topic is now `[inferred-static 2026-10-26]`. No new research (a full pass ran yesterday)._

_Previous: Last `/gr` pass: 2026-10-26 (estate sweep) — CHECK-IN. Inbox empty. BurnoutDecomp has moved from reconstructing source to a playable, Denuvo-free, windowed PC exe with the debug menu (it needs Xbox 360 game data); one topic, pointer sent to the dossier._

_Previous: **Last `/gr` pass: 2026-10-04 (estate sweep, second pass) — CHECK-IN.** Inbox empty; board `OPEN` rows read: a recorded drive with Tefa and the headlight-per-eye launch. Nothing new._

_Previous: **Last `/gr` pass: 2026-09-29 (estate sweep) — CHECK-IN.** Inbox empty. One small topic: a 2020 vorpX profile for the 2008 game also had to fix the shadows under a per-eye camera shift, which backs the board's shadow-pass row (corroboration only)._

_Previous: **Last `/gr` pass: 2026-09-23 (estate sweep) — CHECK-IN.** Checked phunkaeg's *VR Modding Playbook*: no entry for this engine or game. Nothing new._

_Previous: **Last `/gr` pass: 2026-09-17 (estate sweep) — CHECK-IN** (board `OPEN` block + INDEX; one targeted search)**.** Inbox empty. **The project is live again** (the game runs with our logging proxy loaded, 2026-09-17), so its board has real rows. One lead added for the `[PD]` shader-extraction row: the Bundle 2 format and its shader resource type are documented on the Burnout Wiki, and two public extractors exist. Also added the index row this lane owed for the 2026-09-11 vorpX topic, which was committed in a rescue without one._

_Previous: **Last `/gr` pass: 2026-09-10 (estate sweep) — CHECK-IN** (board `OPEN` block + INDEX; nothing searched)**.** Inbox empty. **Nothing new — the board is still empty (`OPEN (2026-09-02): none`)**, the project being paused on the EA App launcher gate rather than on any technical question. ⚠️ **For the modding lane:** my 2026-09-08 `/gs`-era note is still in `engine-research/inbox/` — dossier §4 line 45 still plans the ScyllaHide attach that drop says is dead._

_Previous: **Last `/gr` pass: 2026-09-07 (estate sweep, second pass today) — CHECK-IN** (board `OPEN` block + INDEX + the dossier's attach-workflow plan; no search for this project)**.** Inbox empty. **`OPEN` is still literally `none`** — this project remains idle by decision. ⚠️ **One thing worth knowing before it is picked back up:** the dossier's plan to *"load the ScyllaHide x64dbg plugin … before assuming Denuvo blocks attach outright"* is **blocked, and more firmly than the record shows**. ScyllaHide is ABI-incompatible with the x64dbg build in use (`objdump`-verified by `mad-max-vr`, 2026-08-25), and upstream is **dormant** — v1.4 (2023-03-24) is still the latest release, `master` untouched since 2023-07-29 `[verified-live 2026-09-07, GitHub API]`. ⚠️ Worse for this plan specifically: **the only remaining route — downgrading x64dbg to ScyllaHide's legacy ABI — would break `x64dbg-automate`**, the bridge every project drives the debugger with `[inferred-static 2026-09-07]`. ⭐ The workable shape is a **second, pinned-old x64dbg install** kept apart from the automation one, and the machine already has two installs. Written up and filed in **`mad-max-vr`**, where the measurement lives; deliberately not duplicated here._

_Previous: **Last `/gr` pass: 2026-09-07 (estate sweep) — CHECK-IN** (board `OPEN` block + INDEX; nothing searched)**.** Inbox empty. **Nothing new.** **`OPEN` is literally `none`** — this project is idle by decision (EA App gating), and has been since 2026-09-02. Nothing to research until it is picked back up._

_Previous: **Last `/gr` pass: 2026-09-05 (estate sweep) — CHECK-IN** (board OPEN block + INDEX)**.** Inbox empty. **Nothing new, and nothing checked** — the OPEN block is still `none` and the project remains paused on the EA App gate, which is a launcher/distribution problem rather than a research one. The 2026-09-03 judgement that a **yearly** re-check beats a daily one stands, and this pass deliberately spent no search on it. This project is correctly the estate's lowest research priority until the gate itself changes._

_Previous: **Last `/gr` pass: 2026-09-04 (estate sweep) — CHECK-IN** (board + INDEX)**.** Inbox empty. **Nothing new, and nothing checked** — the OPEN block is still `none` and the project remains paused on the EA App gate; the 2026-09-03 note that a yearly re-check beats a daily one stands._
_Previous: **Last `/gr` pass: 2026-09-03 (estate sweep) — CHECK-IN** (board + INDEX)**.** Inbox empty. **Nothing new, and nothing checked.** The board's OPEN block is explicitly empty and the project remains paused on the EA App gate. One targeted re-check a year from now would be more useful than monthly polling; nothing about that gate changes on a weekly cadence._
_Previous: **Last `/gr` pass: 2026-09-02 (estate sweep) — CHECK-IN.** Inbox empty. **Nothing new, and nothing checked** — the project is paused on the EA App gate, which was re-confirmed yesterday; one day is not long enough for that to change. The board's OPEN block is …_

One thing worth knowing if this is ever revisited: the **2009 original, *Burnout Paradise: The
Ultimate Box*** (Steam app `24740`), is a separate listing from the Remaster, and community threads
there are specifically about avoiding the EA App — but those same threads are people asking *where to
buy it*, which reads as delisted `[hypothesis]`. If it is both obtainable and launcher-free it would
be a viable alternative target for the same game; **neither half of that is established**, and the
first step is simply checking whether it can still be bought legitimately. No research budget was
spent past that, because the project is paused and a decision to unpause is the user's.

Every research topic gathered for this project, newest first. Each row links to a self-contained
write-up in `topics/`. Status tags:

- 🆕 **new** — found, not yet acted on by the modding side.
- 👀 **reviewed** — a modding session has read it and factored it into a decision, but nothing shipped from it yet.
- ✅ **incorporated** — directly led to a real change (code, a test, a note) in one of the other five repos; linked below.
- ❌ **dead end** — checked out, didn't pan out; kept for the record so it isn't re-investigated from scratch.

| Date | Topic | Status | Summary |
| --- | --- | --- | --- |
| 2026-10-26 | [BurnoutDecomp now builds a playable native PC game from source (it needs Xbox 360 game data)](topics/2026-10-26-burnoutdecomp-now-builds-a-playable-pc-exe.md) | 🆕 | A Denuvo-free, windowed `Burnout_PC.exe` with the ARTIST debug menu; stereo would be a source change. Needs a retail Xbox 360 dump. |
| 2026-09-29 | [A vorpX profile for the 2008 game also had to fix Burnout's shadows under a per-eye camera shift](topics/2026-09-29-a-vorpx-profile-also-had-to-fix-burnouts-shadows.md) | 🆕 new | Corroborates the ⭐⭐⭐ shadow-pass row (same symptom, fixable per profile); no technical detail, older D3D9 build. |
| 2026-09-17 | [Pulling shaders out of `SHADERS.BNDL`: the format is documented, two extractors exist](topics/2026-09-17-bundle-2-docs-and-extractors-for-the-shader-pull.md) | 🆕 new | The Burnout Wiki documents Bundle 2 and lists `RwShaderProgramBuffer` (`0x12`) for PC/Remastered; YAP and Bundle Manager extract resources (Remaster support unchecked). Unblocks the board's `[PD]` shader row. |
| 2026-09-11 | [vorpX *does* hook the Remastered exe, but its geometry 3D misses the world](topics/2026-09-11-vorpx-does-hook-the-remaster-but-its-geometry-3d-misses-the-world.md) | 🆕 new | vorpX injects into the Remaster; its geometry 3D stereoises only particles, lights and sky, never the world — a first public data point on how the world pass takes its projection. Narrows the 2026-08-25 vorpX caveat. (Row added 2026-09-17; the topic was committed 2026-09-16 without one.) |
| 2026-08-25 | [Denuvo's 2026 landscape + ScyllaHide](topics/2026-08-25-denuvo-2026-landscape-and-scyllahide.md) | 👀 reviewed | Denuvo's anti-tamper effectiveness has reportedly collapsed industry-wide by mid-2026; ScyllaHide (x64dbg plugin) is the concrete, legitimate tool to try first for debugger attach against `BurnoutPR.exe`'s confirmed Denuvo protection. Factored into ENGINE-DOSSIER.md §4 as the plan for the first live-debugger attempt. |
| 2026-08-25 | [Stereo-3D prior art (HelixMod/3Dmigoto)](topics/2026-08-25-stereo-3d-prior-art-helixmod-3dmigoto.md) | 👀 reviewed | Original game has a D3D9 HelixMod UI-depth fix; no equivalent exists yet for Remastered's D3D11 build. Confirms 3Dmigoto is the right tool class for camera/cbuffer discovery, but no shortcut — reflection work starts from scratch. Factored into ENGINE-DOSSIER.md §6/§7/§11 as the recommended live-analysis instrument (not a shipped dependency). |
| 2026-08-25 | [The BurnoutDecomp project](topics/2026-08-25-burnoutdecomp-project.md) | 👀 reviewed | Active public AI-assisted decompilation of Burnout Paradise (Xbox 360/PS3/PC) — potential source for camera/projection/frame-loop logic, and a data point on the RenderWare question. Factored into ENGINE-DOSSIER.md §2 (softened the RenderWare claim); not yet used for actual camera research (too early). |
| 2026-08-25 | [Community modding tools & injection](topics/2026-08-25-community-modding-tools-and-injection.md) | 👀 reviewed | A working DLL-injection stack already exists for Steam `BurnoutPR.exe` (bo98's loader + Detours), plus a source-available Free Camera mod directly relevant to camera research. Factored into ENGINE-DOSSIER.md §4/§6/§12; our own M0 proxy DLL still being built independently (no third-party loader adopted), per the write-our-own-code policy. |
| 2026-08-25 | [vorpX fails to hook the Steam build](topics/2026-08-25-vorpx-steam-injection-rejection.md) | 👀 reviewed | vorpX can't inject into Steam Burnout Paradise, but the community loader can — vorpX-specific, not a blanket injection block. Factored into ENGINE-DOSSIER.md §4 as a caveat to watch for during first live injection test. |

## How to add a topic

1. New file in `topics/`, named `YYYY-MM-DD-short-slug.md`.
2. One row added to the table above, newest at the top.
3. Update the status tag here as it moves through review → incorporated/dead-end (the modding side should update this when it acts on a lead, so the index reflects reality without the research side needing to poll).
