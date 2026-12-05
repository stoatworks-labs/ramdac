# ramdac

Indexed colour for Resolume Arena/Avenue, as an FFGL effect. The clip becomes an index
buffer and a 16-entry colour table. Each cell is quantised once to a palette entry's index
in OKLab, and the picture is the table looked up by index. Swaps, fades and Deluxe Paint
colour cycling are writes to the table, so the indices never move. C++/GLSL, CMake MODULE →
universal `.bundle` (macOS). MIT. ID `RM01`, display name `SW Ramdac`.

Read `AGENTS.md` before touching the quantiser, the dithers, the adaptive palette, the
table's swap/cycle arithmetic, or any tolerance in the harness.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (writes into Arena's Extra Effects; don't run it from an agent)
- Render offline: `./build/rmtest --out /tmp/frame.png` (the look card, 60 frames in)
- List parameters: `./build/rmtest --list`
- Set anything by name: `./build/rmtest --set "Palette=Commodore 64" --set "Dither=Blue Noise"`
- Press something later: `./build/rmtest --at 30 "Freeze=1"`
- A cycling strip: `./build/rmtest --strip 8 --out /tmp/cycle.png`
- A clip through it: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/rmtest --pipe --size WxH | ffmpeg …`
- The README's figures: `python3 tools/figures.py` (Arena's bundled `IntoTheGlow_02`, ffmpeg, Pillow)

## Verify
- Everything: `tools/verify.sh` takes about eight minutes. It runs:
  - greps for GLSL reserved words, trig and anything WebGL2 lacks;
  - `glslc` on all 9 shaders;
  - the FFGL pin, then a fresh universal build;
  - lipo, plist, version, and an ad-hoc signature;
  - `oxbow probe` and `selftest`;
  - every check at 1280x720 and 320x180, and again on Apple's software renderer;
  - the offline checks and the blue-noise regeneration;
  - `tools/siblings.py`;
  - the negative controls, 37 mutants, the sweep, the kit's "Arena presets" step and the bench.

  `OXBOW=` points at an oxbow binary if `~/Projects/resolume/oxbow/build/oxbow` isn't built.
- **The quantiser**:
  - `--members`: every pixel is a table entry;
  - `--nearest`: the OKLab-nearest index, by the harness's own route;
  - `--tone`: Knoll's counts and Bayer's order;
  - `--diffusion`: Knuth's recurrence, cell by cell;
  - `--still`: frames bit for bit.
- **The table**:
  - `--swap`: Cut keeps every index, Fade is per index on the OKLab segment, Ripple runs in order;
  - `--cycle`: each step a rotation, a period returns, beat and bar;
  - `--clock`: a 499-million-ms host clock;
  - `--adaptive`: bounded settling, 0.002 in OKLab a frame under noise, never worse than median cut, thin white slats kept;
  - `--dac`: the nearest level of each grid.
- **The rest**: `--freeze`, `--resize`, `--alpha`, `--mix`, `--state` (from v0.1.1 also the host's program, framebuffers and the textures on units 0 and 1, and InitGL/DeInitGL on a host with its own state).
- **Resolume's habits (v0.1.1)**:
  - `--repeat`: three draws an instant = drawn once, byte for byte (Adaptive through a moving clip and a cut, cycling Free and on the beat);
  - `--millis`: milliseconds from 499,217,238, three draws an instant: the unit settles by frame 12, no frame steps the cycle past its time;
  - `--idle`: a settled Adaptive skips its median cut and k-means on a still, and the take is byte for byte the computed one.
- `--repeat N` (any mode) draws every frame N times at one host time. A bare `--repeat` is the check; a number after it is the option. The parser only takes an all-digit argument as N, because a plain integer parse would swallow `--size` in `--repeat --size 320x180`.
- **No GL**: `--palettes`, `--custom`, `--oklab`, `--bluenoise`, `--names` (also rejects a control called "Opacity", Arena's own), `--construct` (the process's first constructor under 2 ms with no log folder, then the log made through a path with a quote; it must be the first `RamdacPlugin` the process makes); `--offline` runs all six.
- The checks can fail: `--negative` (12 wrong models), `tools/mutate.sh` (37 mutants, 19 GLSL and 18 C++; `tools/mutate.sh PATTERN` runs only the ones whose description matches).
- No dead controls: `python3 tools/sweep.py` (21 swept, all live; `--bare` lists the 12 that only act in a context).
- Shared colours: `python3 tools/siblings.py` (teletext, copperlist and nesolume, when they're checked out).
- Render cost: `./build/rmtest --bench`.
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`; skipped loudly without the backend checkout).
- CI (`.github/workflows/ci.yml`): a macOS arm64 build with `rmtest --list`, `--offline` and glslc, and an MSVC build. `release.yml` builds the universal bundle and the Windows DLL, runs `tools/wincheck.ps1` on the DLL, and publishes only on a `v*` tag; dispatching it builds without publishing. `tools/wincheck.ps1` loads a built DLL as a host does. It checks the name, ID, type and parameter count; `-Params 26` is the 21 controls plus the About text and four buttons. Change it whenever the control table changes.

## Notes
- **The table is built on the CPU every frame** (`Clut.h`), in double, from the palette, the swap, the cycle and the DAC. The GPU only ever sees 16 RGB entries and an index texture.
- **Nothing in a dither depends on time.** Every rank is a pure function of the cell's position, so a still input gives a still picture. `kHookMovingDither` is the negative.
- **Apple's GPU truncates when it writes half floats**, so every half-float bound in the harness is one ulp (`halfUlp`), not half of one.
- **GLSL division is allowed 2.5 ulp of error**, so the freeze resample uses integer arithmetic; a float `floor()` at a 2:1 edge picks either cell.
- **Near-ties are measured, not guessed**: `nearTie()` perturbs the input by the error it could carry and asks whether the decision can flip.
- **A reference built from the plugin's own function can't fail.** The harness has its own Knuth matrix, its own OKLab route, its own τ and its own DAC rounding.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the element index. The option lists are append-only from v0.1.0.
- GLSL reserved words (`patch sample input output filter common active half layout flat packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh` greps for them. `near` and `far` are MSVC macros; it greps for those too.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About line, or no host can instantiate the plugin. Custom is a real text control, parsed on the render thread.
- `ramdac_core` is an OBJECT library: the plugin registers itself from a file-scope constructor that nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- Generated by stoatworks-backend, never edited here: `source/StoatworksAbout.h` (`scripts/sync-about.py`, from the website's projects.json) and `ATTRIBUTIONS.md` (`scripts/sync-attributions.py`). Change the backend's lists and re-sync; the About block's size is the parameter count, so rebuild and verify after. `StoatworksAboutLinks.h` and `StoatworksAboutParams.h` are the fleet's hand-written FFGL half.

## Arena presets
- SW Ramdac (`presets/arena/Video Effects/SW Ramdac/`) has six, all Arena-only (there is no Preset control): C64 Demo, Game Boy, Teletext, VGA Adaptive, Fire Cycle, Beat Cycle. Ledger `RM01` (`arena_presets_embed(ramdac_core … RM01)`).
- **`presets/arena.json` is hand-written.** Edit it, then `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>` for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the build only embeds the XML. Choices are by option NAME, looked up in `presets/arena-schema.json`; values are slider positions (Cycle Rate = 60·v² steps a second, Adapt = 4·v² s).
- `keep`: Mix, Freeze, Swap, Alpha, Swap To, Swap Style, Opacity. The About block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running Arena; redo it when a control changes. `check` and `shots` need Arena restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only inside Arena/Avenue, once per process, and never deletes: keep preset names stable once shipped. So the constructor does touch the disk inside Resolume; `--construct` runs outside it.

## Not done yet
- In Resolume only driven through its REST API: on macOS Arena 7.29 loaded v0.1.1, listed and recalled the six presets exactly and drew each as a still. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped). v0.1.0's release build passed the fleet's Arena gate on Windows (Arena 7.27.1 on win-lab, software rendering), twice; plugin-bench's `arena/expect/ramdac.json` is its expectation.
- Adaptive's read-back is a synchronous `glReadPixels` every frame it computes; an async (PBO) read-back would add a frame of palette lag.
- The user guide is `docs/USER-GUIDE.md` (and `.pdf`), built by the website's `scripts/build_guides.py ramdac`.

## Browser demo
- `demo/` is <https://ramdac-demo.stoatworks-labs.com> (a route, not a custom domain:
  `wrangler.toml`). `.github/workflows/deploy.yml` deploys it on a push to main.
- After a shader or table edit: `python3 demo/tools/check_shaders.py --write` (verify.sh fails on drift).
- Locally: `python3 -m http.server -d demo`, or `npx wrangler dev` for the real `_headers`.
- Against the plugin: `python3 demo/tools/crosscheck/crosscheck.py` (needs `build/rmtest` or
  `build-verify/rmtest`, Chrome and a GPU). AGENTS.md has the gaps and the last figures.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).

    ~/Library/Logs/ramdac/ramdac.YYYY-MM-DD.log
    %LOCALAPPDATA%\ramdac\logs\ramdac.YYYY-MM-DD.log

`RAMDAC_LOG_DIR` overrides the folder. The folder is made with mkdir(2), never a shell (v0.1.0's `mkdir -p` through `std::system` broke on a quote in the path).
