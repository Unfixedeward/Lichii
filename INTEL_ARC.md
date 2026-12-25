# Lichii for Intel Arc

This fork is upstream [Lichii](https://github.com/zortos293/Lichii) with fixes for Intel Arc GPUs,
made while getting The Legend of Zelda: Ocarina of Time (Switch 2) running on an Arc B580. The
`intel-arc` branch is the released upstream build plus these changes. On GPUs other than Intel it
behaves like upstream, apart from the drawbridge fog and ASTC fixes and the XeSS option below.

It's unofficial. Report problems with these builds in this fork's
[issues](https://github.com/Unfixedeward/Lichii/issues), not to upstream.

Each new upstream build is ported first on its own `intel-arc-<build>` branch (the newest is
[`intel-arc-817`](https://github.com/Unfixedeward/Lichii/tree/intel-arc-817)), and merged into
`intel-arc`, which makes a release, when it's ready. What changed in each port, and why, is under
[Port notes](#port-notes).

Measured on an Arc B580 (driver 101.9150, i7-11700F) with upstream build 130 and these changes, Ocarina's
intro and title screen run at 60 fps, and Hyrule Field at a median of about 37 fps, 45-52 in
stretches and 60 in lighter areas. The same PC ran it at about 10 fps before these fixes.

## Download and install

1. Open the [Releases](https://github.com/Unfixedeward/Lichii/releases) page and take the newest
   build. On Windows, the **PGO zip** is the one to try first; the standard zip is the fallback if
   it doesn't start.
2. Extract the whole zip somewhere and run `lichii.exe`.
3. Since upstream build 150, Lichii keeps its data in `%APPDATA%\lichii` instead of
   `%APPDATA%\eden`, and the first launch asks what to do with the old folder. **Link Old
   Directory** keeps a single folder that older builds use too, with your saves, settings, keys,
   shader caches and `nx2_switches.txt` as they are. **Keep Old Data** copies it instead. Games,
   keys and firmware are not included: use only what you've legally dumped yourself.
4. The built-in updater offers new releases of this fork (not upstream ones, which lack the fixes).
   Builds based on upstream 650 and later also offer a Stable or Nightly update channel: keep
   Stable, as this fork has no nightly builds.

Suggested settings: GPU Accuracy **Fast**, Async shaders **On**. In Ocarina's per-game settings,
try anti-aliasing **No sharpening**: it skips the game's sharpening network, the single heaviest
GPU job (about 6 ms per frame on a B580). Keep your Intel graphics driver up to date.

The first launch of a game builds its shaders, which takes a while. That's normal.

Cutscenes and the title screen: upstream (since build 125) replaces Ocarina's movie network with a copy
of its input (#721). That network cost about 33 ms of GPU time a frame even on NVIDIA and held the
intro and cutscenes at 11 fps on a B580 with the audio falling behind.

## What it changes on Intel

| Change | Why | Switch |
|---|---|---|
| Game's matrix math on the Arc's matrix units (XMX) | Ocarina's sharpening network uses the Switch 2's matrix instructions, and Arc (Xe2) has only 8x16x16 matrix units. Up to build 650 this fork ran each one as two 8-row products (zortos293/Lichii#779 by Dylan Hachmann, by way of Fritchii); on a B580 under Linux that took the intro from 12 to 60 fps. Since build 715 upstream does it itself, as one transposed product each (#3492), and this fork uses upstream's. The log says "Guest tensor operations run on 8x16x16 cooperative matrices" when it's on. | `EDEN_NX2_INTEL_XMX=0` turns it off |
| Faster software tensor math (fallback) | When the matrix units can't be used, the software path reads other lanes with quad and subgroup broadcasts instead of per-lane shuffles, which Intel's compiler turns into slow indirect register reads. On the Frizti fork this took a B580 from about 10 to 30+ fps. Upstream's shared-memory version for Apple GPUs (build 650) is left as it is. | `EDEN_NX2_HMMA_BROADCAST=0` turns it off |
| Only counter reports wait for their fence at Fast/Low GPU accuracy | Upstream PR #337 makes every fence-flagged report wait for its fence, which fixes white flashes on leaves and walls. A semaphore payload is known when it is sent, so here it still lands at once: holding it turned the waits on it into drains (about 3 fps in Kokiri Forest on a B580). Since build 386 such a payload is synced to the GPU by its value rather than read back from its query, like upstream's immediate payloads (#2425), because the query can be freed before that sync runs. Since build 817 the query is freed only after the report lands, because upstream now reads the report's address from it then (#3786). | `EDEN_NX2_FENCE_REPORTS=2` every report (upstream), `=0` none |
| Shader barriers | Since build 228 this is upstream's: on Intel, barriers in uniform control flow stay, and divergent ones become memory barriers or, in compute shaders, run whenever the whole workgroup agrees (#1677, #1742). Before, this fork kept every barrier on discrete Arc cards, which `=0` still does. | `EDEN_NX2_INTEL_STRIP_BARRIERS=0` keeps every barrier |
| Occlusion checks resolved on discrete Arc cards | Upstream skips them on Intel at Fast/Low accuracy, which draws glows and flares that should be hidden behind walls. | `EDEN_NX2_INTEL_SKIP_OCCLUSION=1` skips them |
| Optional native float16 on Intel | Off by default, as upstream. | `EDEN_NX2_INTEL_FP16=1` |
| ASTC textures with unset component types read correctly | Ocarina's sRGB ASTC 10x6 textures were read as plain pixels. | none |
| FPS log | The frame rate and the slowest frame every N seconds, in the log. Handy for comparing builds. | `EDEN_NX2_FPS_LOG=10` |
| Log of the cooperative matrix shapes your GPU offers | Shows whether the matrix units could run the tensor network natively. | none |
| Dynamic vertex input on discrete Arc cards | Lichii's old-driver check reads Intel's version numbers wrongly and turned VK_EXT_vertex_input_dynamic_state off on every Intel driver. Discrete Arc cards keep it (integrated GPUs don't). It also lets shader caches made on NVIDIA or AMD match. | `EDEN_NX2_INTEL_VIDS=0` turns it off |
| Shader caches from another GPU or driver | Upstream build 130 has a new shader cache (v2) whose pipeline keys leave out the driver, so a driver update or a cache made on another PC is used as it is. Older caches are converted on first boot. | none |
| No white fog at Hyrule Field's drawbridge | Upstream #820 emulates "noperspective" varyings for every GPU; it fixes a red line in the Royal Family's Tomb that only AMD's driver draws, and made the drawbridge fog solid white (Fritchii reverted it). Off here. | `EDEN_NX2_NOPERSP_AS_SMOOTH=1` turns it on |
| Intel XeSS upscaling in Ocarina of Time | See [Intel XeSS](#intel-xess) below. | Graphics setting, or `EDEN_NX2_XESS=1` |
| Quitting waits for a long shutdown | This fork's fix from Fritchii is in upstream since build 177 (#1576). | none |

### Switches

Switches are `NAME=VALUE` lines, one per line, in `nx2_switches.txt`; `#` starts a comment. Put
your own in `%APPDATA%\lichii\nx2_switches.txt` on Windows (`%APPDATA%\eden` before build 150;
with Link Old Directory they're the same file), which overrides the `nx2_switches.txt` next to
`lichii.exe` and survives updates. They're read when Lichii starts.

## Intel XeSS

Upstream lets Ocarina of Time replace its own upscaler with AMD FSR 3.1 (or FSR 4 on Radeon). This
fork adds Intel's XeSS Super Resolution as a third choice, through Intel's XeSS SDK 3.0.2 for
Vulkan. On Arc it runs on the matrix units (XMX); other GPUs run Intel's slower DP4a version.

To turn it on, in Graphics:

1. **Use AMD FSR 3.1 upscaling in Ocarina of Time**: on (this is the switch that replaces the
   game's upscaler).
2. **Use Intel XeSS in place of FSR 3.1**: on.

Restart the game. The log then shows `Intel XeSS: ... (Quality preset)` once and
`Ocarina XeSS evaluated` lines every 120 frames. If XeSS can't run, the log says why and FSR is
used instead.

- XeSS needs Intel's `libxess.dll` next to `lichii.exe`. The Windows release zips include it, with
  Intel's licence in `LICENSE-XeSS.txt`. Only a DLL signed by Intel Corporation is loaded.
- Lichii's glow and particle mask (made for FSR) isn't given to XeSS, as Intel advises unless it
  clearly helps: XeSS drops its history wherever it's set. The first XeSS build gave it; it was
  turned off after XeSS was reported to look poor on a B580. `EDEN_NX2_XESS_MASK=1` gives it anyway.
- After a pause in the game's rendering, XeSS starts its history over, after the same time as
  upstream's FSR and DLSS: 1 second in builds based on upstream 650, 250 ms before.
- The preset follows Lichii's resolution: XeSS picks the preset whose input range holds the
  render size. The RCAS sharpness slider doesn't apply to XeSS.
- `EDEN_NX2_XESS_JITTER=flipy` (or `flipx`, `flipxy`) flips the camera jitter for XeSS, and
  `EDEN_NX2_XESS_MOTION` the same for motion. XeSS takes the same values as FSR by default. If
  fine detail (grass, fences) shimmers while Link stands still, try `EDEN_NX2_XESS_JITTER=flipy`.
- XeSS Frame Generation isn't available: Intel only offers it for DirectX 12, and Lichii renders
  with Vulkan. Upstream's own frame generation runs on any GPU, Arc included: Graphics, **Enable Frame
  Generation**, type **Lichii Optical Flow Frame Generation** (called Optical Flow Interpolation
  before build 366). Upstream's FlyHigh frame generation (since build 386) hasn't been tried on Arc.

## Upstream changes that matter on Arc

- **Query waits on Intel's Windows driver** (build 650, #2866): copying query results now waits on
  the newest query only. Intel's Windows driver waited on each query separately, which upstream
  measured at about 2.7 ms a frame on an Arc. Intel's Linux (Mesa) drivers keep the old waits.
- **Render thread** (Graphics > Advanced > Render thread, on by default since build 650): a third
  GPU thread that records Vulkan commands. Its first version, on by default in build 366, cost
  about 70% of the frame rate in one of upstream's Ocarina tests, and build 386 turned it off.
  Upstream has since reworked it and turned it on for every driver but AMD's Windows driver and
  Macs, Intel's included. Build 650 runs Ocarina well on a B580 with it on, though it hasn't been
  timed on and off here: if a build runs slower than the one before, turn it off (or set
  `EDEN_NX2_RENDER_FOLLOWER=0`), restart the game and compare. The log says
  `GPU render thread: on` or `off`.
- **Ocarina fixes** (build 650): volumetric fog corruption, Water Temple stalls and Hyrule Field
  performance (#3259, #3206, #3246).

## Port notes

Newest first. Each port keeps every change above; these are the ones that needed more than
re-applying.

- **Build 817** (branch `intel-arc-817`, not yet released). Upstream now runs guest HMMA on Arc's
  8x16x16 matrix units itself (#3492, by jconabree), as one transposed product per HMMA where this
  fork ran two, so the fork's version is dropped; `EDEN_NX2_INTEL_XMX=0` still turns it off.
  Upstream also changed report operations to read their address from the query when they run
  (#3786). The semaphore payloads this fork doesn't hold for their fence used to free their query
  at once, so a reused query could have sent a value to the wrong address; each now frees its own
  query once it has landed. (The first version of this port put them on upstream's release list
  instead, which belongs to the fencing thread, while they run on the GPU thread. That corrupted
  the list and crashed Ocarina on a B580, in `igvk64.dll`.) The release notes carry upstream's warning for anyone who
  used Help > Restore Previous Version.
- **Build 650** (release build-1006). Upstream added its own HMMA paths for
  Apple GPUs (8x8x8 cooperative matrices, and a shared-memory software version). The Arc 8x16x16
  path and the Intel broadcast fallback now sit beside them, and the HMMA code for NVIDIA and AMD
  is the same as upstream's. XeSS takes upstream's longer history pause limit. The redesigned
  About dialog links to this fork. The release workflow leaves out upstream's new `nightly.yml`,
  which would build and publish a nightly every 4 hours. It also installs the Vulkan loader's
  development files before building fsr4-vk, the FSR 4 library in the Linux packages: GitHub's
  runner image no longer has them, which upstream's cached build of fsr4-vk hides, so the first
  release attempt (build-1005) failed on Linux and published nothing.
- **Build 410.** No conflicts in the code.
- **Build 386.** Upstream found that a query freed early can be reused before its value is synced
  to the GPU, and syncs immediate payloads by value (#2425). The semaphore payloads this fork
  doesn't hold for their fence are freed early the same way, so they're now synced by value too.
  Releases keep their compiler caches on `intel-arc`, since upstream's workflow now saves them only
  on its `nx2` branch.
- **Build 366** (release build-1004). The ASTC fix moved into upstream's new
  `TryPixelFormatFromTextureInfo`. The release workflow now builds every push to `intel-arc` with
  no path filter: GitHub checks only the first 300 changed files against a path filter, an
  upstream update changes thousands, and so the Build 341 release push built nothing (GitHub had
  also switched Actions off on the fork) until it was started by hand.
- **Build 341** (release build-1003). Barriers follow upstream's handling of divergent control
  flow on Intel (#1677, #1742) instead of keeping every one; `EDEN_NX2_INTEL_STRIP_BARRIERS=0`
  still keeps them all. The payload-sync change was re-applied to upstream's rewritten report
  operations.

## Building from source

The `intel-arc` branch builds like upstream; see [docs/Build.md](docs/Build.md). Releases are built
by `.github/workflows/release-binaries.yml` on every push to `intel-arc`, the same way as
upstream's: clang-cl with ThinLTO on Windows, plus a PGO variant trained on Ocarina of Time.

If you build on Windows with Visual Studio 2026 (MSVC 14.51) and clang-cl, add
`-D_USE_STD_VECTOR_ALGORITHMS=0` to the C and C++ flags: that version of the C++ library fails
with "static assertion failed: unexpected size" in `std::find` (microsoft/STL issue 6294).
Visual Studio 2022 doesn't need it.

## Credits

All the emulator work belongs to the Lichii, Eglantine, Eden, yuzu and Sudachi developers; see
[README.md](README.md#credits-and-license). The Intel Arc fixes are released under the same
license (GPL-3.0-or-later). XeSS is Intel's: the SDK headers in `externals/xess` are MIT, and
`libxess.dll` is distributed unmodified under the Intel Simplified Software License.
