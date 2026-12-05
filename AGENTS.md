# AGENTS.md: Ramdac

The why. `CLAUDE.md` has the commands; `README.md` the claims and the numbers;
`~/Projects/resolume/specs/SPEC-ramdac.md` the spec it was built to.

Released at **v0.1.0** on 2026-11-02. **v0.1.1** adds Arena-native presets (six, see
*Arena-native presets*) and the fixes under "Resolume's habits, found for v0.1.1" in the
traps. On macOS Resolume has only driven it through its REST API (the presets).
v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped).

## The idea

Asked for on 2026-11-02, relayed from Allan's session: an effect that forces a clip or a
comp into a limited palette of 8 or 16 colours and lets you swap palettes. It was to have:

- real published palettes, a user palette and an adaptive one;
- OKLab distance;
- dithers that don't crawl on a still frame;
- palette swap, the payoff: hard swap, crossfade by index, and Mark Ferrari / Deluxe Paint
  colour cycling.

The one mechanism is an **indexed framebuffer and its RAMDAC**. The clip is averaged
into cells, each cell is quantised once to a palette index, and the picture is a
16-entry table looked up by index. `Clut.h` rebuilds the table on the CPU every frame,
in double. Swap, fade, ripple, cycle and the DAC are all writes to it, and the index
buffer never hears about them. Everything the README lists falls out of keeping the
index and the colour apart: every pixel a member, a swap that keeps the structure, a
fade with 16 colours at every instant, cycling on a still buffer, and Freeze.

The passes (`Shaders.h`):

1. **grid**: the clip's linear-light mean per Pixel Size cell, alpha-weighted,
   RGBA16F.
2. **analysis** (Adaptive only): one sample per block of the grid, at most 96×54,
   read back. See below for why it isn't the block's mean.
3. **quantise**: None, the Bayers and Blue Noise, all in one pass.
4. **diffuse / settle / gather**: Dot Diffusion, 64 classes × (diffuse + settle),
   then a gather that unpacks the class blocks into the index texture. That's 128
   draws and a gather.
5. **display**: the table looked up by index, then alpha and Mix.
6. **resample**: under Freeze, a new raster or Pixel Size takes the old index under
   each new cell's centre, by an integer law.

## Decisions taken without asking (the brief says decide and write it down)

- **Name and ID.**
  - `ramdac` is the chip that held the colour table and turned an index into a
    voltage. It names the mechanism, as copperlist, genlock and teletext do. No folder
    under `~/Projects/*/` has the name.
  - Display name `SW Ramdac`, ID `RM01`. RD01, the obvious one, is resodoom's. RM01 is
    in no `*/source` in the fleet, and PG01 and HF01 (the sibling sessions') aren't
    used.
  - Bundle `com.stoatworks.ffgl.ramdac`, harness `rmtest`.
- **Where it lives.** Built in `~/dev/ramdac` (the worktree guard blocks a new repo
  under `~/Projects` before it exists), then moved to `~/Projects/resolume/ramdac` as
  its own git repo on `main`, as slitscan was. Public at
  [stoatworks-labs/ramdac](https://github.com/stoatworks-labs/ramdac) since
  2026-11-02, when Allan gave the go-ahead to release it.
- **The release plumbing is slitscan's, from its origin/main.**
  - `.github/workflows/ci.yml` and `release.yml` were copied after slitscan's
    installer fix (08b5214) and renamed; their history comments were rewritten for
    ramdac. `scripts/release-lib.sh` is the backend's current copy, which has
    `rl_nsis --ffgl`.
  - The workflows exist because the repo is public: the fleet rule is no workflows
    on a private repo.
  - `source/StoatworksAbout.h` and `ATTRIBUTIONS.md` started as hand copies. Since
    registration (2026-11-02) the backend's `sync-about.py` and
    `sync-attributions.py` generate them; its attribution lists were seeded from
    the hand file. The generated About has a guide link, so it has four buttons and
    the DLL 26 parameters (`wincheck.ps1 -Params 26`).
- **What it doesn't redo.**
  - **nesolume** has console rasters, attribute clash, HAM and broken VRAM. Ramdac has
    no attribute cells and no machine raster; Pixel Size is a plain grid.
  - **teletext** has the serial-attribute encoder. Ramdac's Teletext palette is its
    eight colours, per pixel, with no attribute rules.
  - **copperlist** writes registers per line. Ramdac writes the table once a frame.
  - **receipt and fax** are 1-bit printers with Floyd–Steinberg on the CPU. Ramdac's
    error diffusion is Knuth's dot diffusion, on the GPU.
- **Shared colours.** Where a sibling holds a palette, the values are the sibling's:
  teletext's bits, copperlist's ×17, and nesolume's Game Boy, NES and Spectrum.
  `tools/siblings.py` reads their source and checks it in `verify.sh`.
- **The C64 is not nesolume's.** nesolume labels its table "Pepto's measured VIC-II
  palette", but its values (red 136,57,50) aren't on Pepto's 2001 page (red 104,55,43);
  only 2 of 16 match. Ramdac uses the page's. `siblings.py` prints the difference rather
  than failing. nesolume probably took a later rendering of Pepto's palette (VICE ships
  several). Which one to standardise on is Allan's call.
- **Palette sources, settled on 2026-11-02:**
  - **PICO-8:** a tutorial site gives colour 11 as #00E756. The PICO-8 wiki's Palette
    page and Lospec both give #00E436, and Lexaloffle's manual names colours but gives
    no hex. Ramdac uses #00E436.
  - **Workbench 1.3 and 2.0:** checked against AmigaFFH's `amiga_palettes` data (the
    `.rda` file itself, decompressed).
  - **Amstrad CPC inks:** checked against SOFT968 Appendix V. MAME gives the three gun
    levels.
- **CPC is 14 colours.** Inks 14 and 15 flash at power-on (1/24 and 11/16), and a
    flashing ink isn't a colour.
- **Order defaults to Lightness**, so a Ripple runs dark to light and a cycle range
  is a run of neighbouring lightnesses. Native keeps the machine's own register order,
  which is what a real CRNG range meant.
- **Swap's partner** for different sizes is j = ⌊(i + ½)·M/N⌋: identity when M = N,
  spread evenly otherwise.
- **Cycle.**
  - **Range:** one range, not DPaint's several, each at its own rate.
  - **Ping-Pong** is offered, but isn't CRNG's and says so.
  - **Rate:** 0–60 steps a second, CRNG's whole range (16384 = 60/s), or a step a beat
    or a bar.
  - **Step count:** `floor( phase + 1e-6 )`, so a phase that is a whole number in exact
    arithmetic doesn't land a step short in double.
- **The DAC rounds to the nearest level**, with a tie going to the lower level, and
  widens by bit replication, so 4 bits is copperlist's ×17 exactly.
- **The defaults** are PICO-8 through Bayer 4 at Pixel Size 2, which shows what the
  plugin is the moment it's dropped on a clip. Swap waits on the C64 with a Fade, and
  cycling is off. The Custom default is the plugin's own eight colours, not anybody's
  published palette.
- **The option lists are append-only from v0.1.0**, because a saved composition holds
  the index.

## Adaptive

- **The palette.** Median cut seeds it on the first frame or a change of Colours. Then
  Lloyd's k-means refines it each frame, warm-started from the last frame's centroids,
  so an entry stays the same entry. An empty cluster is re-seeded at the sample
  farthest from its centroid. If the warm result ends worse than this frame's median
  cut, the median cut is refined instead and matched to the old entries.
- **What's shown.** It follows the target through a one-pole of Adapt seconds,
  α = 1 − exp(−dt/τ). It snaps to the target once within 1e-3 in OKLab, or once both
  round to the same DAC code, so a still clip reaches a still palette in a bounded
  number of frames.
- **The samples** are colours the cells actually have. For each block of the grid the
  analysis pass:
  1. picks one cell, by a fixed hash of the block (Wellons's lowbias32);
  2. averages the block's cells within 0.04 in OKLab of it, two just-noticeable
     differences.

  The first build averaged the whole block. On a card of white slats a pixel wide, one
  column in eight over navy, that gave a palette whose lightest entry was #717483, and
  not one slat pixel was white. A block's mean is a colour no cell has. The picked
  cell keeps the slats white. The like-mean is there so grain is still averaged where
  the block is one colour. That's the reasoning; it wasn't measured. A plain hashed
  pick kept the slats white too, and under the noise check both stepped the same
  saturated green by 2 codes. The hash means a still clip gives the same samples every
  frame, and a regular pattern can't alias against a regular stride (a plain stride
  over 1280 columns never lands on a slat one column in eight).
- **How the noise check changed.** The noise check used to say "no entry moves more than
  a code a frame". With the new samples, one saturated green at 320×180 stepped 2 codes
  of red on an OKLab move of 0.0016. Near the gamut edge a tiny move is two codes of
  one gun, so a 1-code bound had only held by luck. The check is now in OKLab, where the
  one-pole works: a tenth of a JND (0.002) a frame, measured 0.0014 and 0.0016. **The
  bound was set after seeing those numbers.** The negative it has to catch (a fresh
  median cut every frame) moves 0.07–0.12, which it does.
- **Not the sampling.** In the README figure the adaptive panel's highlights were grey at
  the default Adapt. That was the one-pole, not the sampling: the clip strobes. Its white
  panels are on from about 1.45 s to 1.75 s, and the figure's frame is 0.2 s into the
  flash. At Adapt 0 the palette has #FBFDFE. The figure shows Adapt 0 and says so.
- **Once an instant (v0.1.1).** The k-means warm-starts from its last answer, so every
  extra draw of the same frame refined it again: Resolume's preview and output showed
  different palettes (`--repeat`: 14 of 30 sampled frames on v0.1.0's code, up to 13 796
  values apart between the draws of one instant) and it settled faster than Adapt said.
  `runAdaptive` now runs on the first draw of an instant only (`adaptiveThisTime`, reset
  by `isRepeatDraw`).
- **Idle on a still (v0.1.1).** `Adaptive::Update` returns at once when the samples
  (memcmp of the read-back), Colours and DAC equal the last frame's and that frame was a
  fixed point: the target unmoved and the shown palette on it. Every step is a function of
  those, so the frame would be the last one to the bit. Update 1.22 ms → 0.002 ms on a
  still clip. `--idle` compares against `SetAdaptiveNoSkipForTest` (every frame computed).
  `Reset` keeps `noSkip` as it keeps `cold`.
- **The read-back is synchronous**, as nesolume's and receipt's are: a `glReadPixels`
  every frame Adaptive computes (still paid on an idle frame, which needs the samples to
  know it is idle).

## The traps actually hit

Ordered by how much they would have cost.

- **Apple's GPU truncates when it writes half floats.** A diffusion error stored as
  −0.851020 comes back as −1742/2048. Every half-float bound in the harness is
  therefore one ulp (`halfUlp`), not the half-ulp that rounding would give. Cell means
  measured exactly one ulp off before this was understood.
- **GLSL division is allowed 2.5 ulp of error.** The Freeze resample did
  `floor( ( x + 0.5 ) * old / new )`, so at a 2:1 edge it picked either cell. The
  harness had skipped every cell "too near an edge to call", all 14 400 of them, so
  the check was vacuous. The shader now uses the exact integer law
  `( ( 2x + 1 ) * old ) / ( 2 * new )`. The harness uses the same law, counts the
  on-edge cells and judges them, and gets 0 wrong.
- **Near-ties are measured, not guessed.** A fixed "too close to call" margin skipped
  5% of cells on the C64 and 80% under Bayer 8. `nearTie()` perturbs the input by the
  error it can carry (`kFloatSum`, `kMatrixRoute`) and asks whether the decision can
  flip. Skips are now 0.3% for `--nearest` and at most 17.5% for Bayer 8 tone on
  colour palettes, where 64 candidates are each a chance to tie.
- **A reference built from the plugin's own function can't fail.** The harness first
  took Knuth's class matrix from `Dither.h` and τ from `AdaptFromParam`, so a mutant
  in either passed everything. It now has its own transcription of the matrix (from
  US 8,077,355 B2's Table 2) and its own τ = 0.3, plus a check that the plugin's
  matrix equals it. It also has its own OKLab route through XYZ, its own Bayer matrix,
  its own Knoll candidates and its own DAC rounding.
- **"Settled" isn't two equal frames.** `--still` on Adaptive took two equal pictures
  as settled while the one-pole was still moving entries under a code. It now waits
  until the plugin's own shown palette equals its target and the target stopped
  moving.
- **Mutants that survived.**
  - Ripple at (i + 2)/(N + 2) passed a three-point check, so Ripple is now judged at
    nine points.
  - A DAC rounding tie the wrong way passed a grid check, so `--dac` now also requires
    PICO-8's sixteen to land on the nearest level.
- **The opaque look card hid Alpha.** Alpha did nothing measurable on an opaque card,
  so the sweep called it dead. `--card alpha` has a half-covered third and an uncovered
  sixth.
- **`near` and `far` are MSVC macros**, and `verify.sh` greps for them. BSD sed has no
  `\b`, so renames went through perl.

### Resolume's habits, found for v0.1.1

Each has a check; `--repeat`, `--state` and `--construct` fail on v0.1.0's code.

- **Resolume draws each instant several times** at one SetTime (preview, output,
  thumbnails). **The fleet's repeat guard is `isRepeatDraw()` in `Ramdac.cpp`**: a draw
  whose host time moved by less than `kRepeatSeconds` (0.0005 s, and not backwards) is a
  repeat, for up to `kMaxRepeats` (8) in a row; more is a stopped clock and every draw
  counts again. Before the unit is voted the window is in raw units, which in
  milliseconds is 0.5 µs: an exact repeat only. A repeat moves neither the clock, the
  cycle nor the adaptive palette (above). `--repeat` draws three reels once and three
  times an instant; its negative is `SetCountRepeatsForTest`.
- **`--repeat N` against `--repeat`.** A bare `--repeat` is the check; a number after it
  is the option that draws every frame N times. The parser takes the next argument as N
  only if it is all digits: a plain integer parse would swallow `--size` in
  `--repeat --size 320x180`.
- **The host's GL state.** `ScopedGLState` now also saves and restores the program, the
  draw and read framebuffers, the textures on units 0 and 1 (every ffglex scoped binding
  and `unbindTextureUnits` leaves 0 there) and the host's active unit's texture, and sets
  unit 0 active for the passes. InitGL (the quad leaves the vertex array and array buffer
  at 0; the mask's upload leaves unit 0's texture at 0) and DeInitGL hold one too.
  `--state` on v0.1.0's code: 27 items wrong over eight frames, InitGL 3.
- **The log folder took a shell.** `Diag` made it with `mkdir -p` through `std::system`:
  4.5 ms at the first log line, and a quote in the path ended the shell's quoting, so no
  folder and no log. It is mkdir(2) one component at a time now. `--construct` (no GL)
  times the process's first constructor (bound 2 ms; 28 µs, and v0.1.0's was already
  54 µs: the shell ran at InitGL's first line, not in the constructor) and then opens the
  log through `"O'Brien's logs/a b"`. **The constructor does touch the disk inside
  Resolume**: `installBundled` writes the presets there, once per process, and its logger
  (`presetLog`) calls `diag::init` itself so the line isn't lost. Outside Arena or Avenue
  it does nothing, which is what `--construct` sees.
- **A control called Opacity** would collide with Arena's own on an effect. `--names`
  rejects one.
- **`--millis`** is the host's clock as Resolume sends it: milliseconds from 499,217,238,
  three draws an instant, paced at 60 a second. The unit must settle on milliseconds by
  frame 12 (it does at 4), and no frame may step the cycle past its frame's time. It
  passed on v0.1.0's code too; it is there for the mutant that makes the frame leaving
  the wall clock step across the two clocks (`lastNow = +1.0`), which steps 7.5.

## Verified, and assumed

Verified on this Mac (numbers in README Status): everything `tools/verify.sh` runs.

For v0.1.1 (2026-12-05, same machine): `tools/verify.sh` all green against a fresh
universal build, the `oxbow` step and the "Arena presets" step included; 18 picture checks
on Apple's software renderer as well as the GPU; 12 negative controls and 37 mutants
caught. In Arena 7.29 on macOS, through its REST API, the plugin loaded, all six presets
were listed and each recalled exactly (`arena_presets.py check`), and each was drawn there
as a still on a test picture (`arena_presets.py shots`). None was checked moving.

Assumed, not measured:

- **Resolume's input arrives sRGB-encoded and premultiplied.** The plugin linearises
  with IEC 61966-2-1 and un-premultiplies per cell. A host that hands over linear or
  straight alpha would be read wrongly.
- **The host's beat.** Cycle Sync reads `SetBeatInfo`'s bar phase and BPM, as the
  fleet's other plugins do. It hasn't been watched following Arena's transport: the Arena
  gate measures stills.
- **Dot Diffusion's tone runs light.** On a two-colour palette over flat dark greys it
  drifts: 0.03 → 0.12 and 0.18 → 0.25 in linear light. `--diffusion` accounts for
  every bit of it: the barons' error, what goes off the edges, and what the clamp cut.
  It's the clamp. The decision is in OKLab, whose black–white midpoint is 0.125 in
  linear light, so a dark cell that tips white leaves −0.875 of error, and the next
  cell's clamp to [0, 1] throws most of it away. On real palettes it's small: on the
  clip, PICO-8's and the C64's mean light is within 2% of the clip's for every dither.
  Carrying the error unclamped (OKLab's cube root already takes negative light) is the
  obvious fix. It wasn't made, because it changes the recurrence the harness checks
  and needs its own bounds.
- **OKLab on the GPU** is `sign( x ) * pow( |x|, 1/3 )` in float. Against the harness's
  route through XYZ in double it's within 8.7e-5 over 4096 colours, and the near-tie
  margins carry that (`kMatrixRoute` = 1e-4).

## Would this hold on another rasteriser, at another raster?

Everything below runs at 1280×720 and 320×180, and again on Apple's software renderer
at 320×180, in `verify.sh`.

- **`--members`, `--swap`, `--cycle`, `--freeze`, `--dac`:** compare 8-bit outputs with
  the table the plugin uploaded, or with each other. These are exact and
  raster-independent.
- **`--nearest`, `--tone`, `--diffusion`:** read the GPU's own cell means and errors
  back, and judge each decision against the harness's double-precision model. Decisions
  within the input's rounding of a tie are counted and skipped. The rounding bound is a
  half-float ulp plus float sums, and on a rasteriser that rounds instead of
  truncating it would only be looser than needed.
- **`--still`, `--clock`, `--mix` at 0:** bit for bit.
- **`--repeat`, `--idle`:** byte for byte against the same take drawn once, or computed
  every frame. The guard is on host time, not pixels.
- **`--millis`:** the plugin's own clock and cycle phase, in double.
- **`--state`:** GL state read back through the API: exact, and raster-independent.
- **`--resize`:** the integer law, exact anywhere.
- **`--adaptive`:** the plugin's own state, in double, plus the output for the slats.
- **No GL:** `--palettes`, `--custom`, `--oklab`, `--bluenoise`, `--names` and
  `--construct`.

## The negative controls and mutants

Each check fails against a wrong model. `--negative` has 12:

- nearest by RGB distance;
- Knoll's error kept in OKLab instead of light;
- a dither threshold that moves with the frame;
- Knuth's weights swapped;
- a Cut that re-quantises to B;
- Forward and Reverse turned round;
- the cycle's phase from the host's float time;
- a fresh median cut every frame, shown at once;
- the block mean for Adaptive's samples;
- a resize that clears the frozen indices;
- every draw counted as a new instant (v0.1.1, `--repeat`);
- a white-noise mask.

`tools/mutate.sh` changes one character of the shipped GLSL or C++ 37 times (19 GLSL,
18 C++) and requires the named check to fail. All 37 are caught. They cover:

- **The clip:** decoded at gamma 2.5.
- **OKLab:** its matrices, cube root and distance, on the GPU and the CPU.
- **Pattern dither:** Bayer's rank and candidate count, blue noise's rank shift, and
  Knoll's error, attempt and rank side.
- **Dot Diffusion:** the donor's tile, the error kept, the gather's row, and Knuth's
  weight and class matrix.
- **Output:** Alpha's coverage both ways, Mix, and the resample's half cell.
- **Adaptive:** the like-radius and the one-pole's step.
- **Swap:** its partner, Fade and Ripple.
- **Cycle:** its direction, Ping-Pong's way back, the step count, beats to the bar and
  Cycle Rate's mapping.
- **The DAC:** its widening and its rounding.
- **The host's clock (v0.1.1):** the repeat guard (`<=` → `>=`, `--repeat`) and the frame
  that leaves the wall clock for the host's (`--millis`).

**The recorded GLSL mutation** (the brief asks for one written down): in the quantise
pass, Knoll's error `error += t - PalLin[ e ];` becomes `error += t + PalLin[ e ];`.
`--tone` then fails with "320x180 Bayer 2 on black and white: 20160 of 57600 cells
wrong", and every Bayer and Blue Noise case after it fails the same way. Two others,
for the record:

- OKLab's gamma 2.4 → 2.5 fails `--nearest` with "means within 401.55 of a half's ulp".
- The gather's row 8 → 9 fails `--diffusion` with "24061 cells gathered wrongly".

## The sweep's honest list

`tools/sweep.py` sweeps all 21 controls, each in a context where it should act, and
finds all of them live:

| Context | Controls |
| --- | --- |
| Palette=Adaptive | Colours, Adapt |
| Palette=Custom | Custom |
| Swap=1 | Swap To, Swap Style |
| Cycle on | the Cycle group |
| `--card alpha` | Alpha |
| Freeze pressed at frame 75 | Freeze |

`--bare` (no context) lists 12 as dead: Colours, Adapt, Custom, Order, Swap To, Swap
Style, Cycle Rate, Cycle Sync, Cycle Start, Cycle Length, Cycle Blend and Alpha. Each
only acts in its context: Order only matters once something reads the index's order (a
swap or a cycle), and Alpha only on a clip with coverage below 1. That run exits 1 on
purpose.

## The browser demo (2026-11-02)

`demo/` is the page for <https://ramdac-demo.stoatworks-labs.com>, built to the fleet's
`resolume-demo` kit rules (`~/Projects/resolume/specs/DEMO-BRIEF.md`) from slitscan's. What a
reader of it must know:

- **The shaders are the plugin's**: all eleven pieces plus kVersion, spliced by
  `demo/tools/check_shaders.py --write` into `demo/shaders.js` and compared character for
  character, with the JOIN on both sides (`Assemble( Pass )`, kPaletteCommon for analysis,
  quantise and diffuse only, InitGL's eight stages, plugin.js's copy). All eight programs
  compile in WebGL2 as spliced. The same script splices and checks `demo/tables.js`: the
  blue-noise mask, Knuth's class matrix, the eleven published palettes, the Custom default
  and the analysis grid's size. `tools/verify.sh` runs it.
- **The CPU half is a port**, in double, between the PORT markers in `demo/plugin.js`:
  Controls.cpp, the functions of Palettes.cpp, Clut.cpp, Adaptive.cpp and Dither.cpp's plan;
  and between the FRAME markers, the CPU half of Ramdac.cpp. Change those and you change the
  port too. Not ported: the clock-unit vote (the page's clock is seconds) and the
  negative-control setters (Hooks stays 0).
- **Every uniform is typed.** The kit's `Program.set()` sends glUniform1f, which on an
  `int` is an error the shader never sees. plugin.js reads each program's active uniforms
  back and its setters throw on a type mismatch. Shaders.cpp
  declares 24 int or ivec2 uniforms and 12 samplers.
- **Same formats**: grid, indices and classes RGBA16F, the analysis RGBA32F and read back
  synchronously as floats (EXT_color_buffer_float, or the page stops and says so).
- **No host tempo**: Cycle Sync's Beat and Bar count the plugin's own 120 BPM. The four
  counts (FF_TYPE_INTEGER) are dropdowns of their ranges.
- **The page's own `differences` list says all of this on the page.** Keep it true.

How it was verified, and how to again (it needs this Mac's GPU and Chrome, so verify.sh does
not run it): `python3 demo/tools/crosscheck/crosscheck.py [--size 1280x720]` renders 24
cases through `rmtest --pipe --bpm 0` and through the page, 60 frames of rmtest's card, and
compares the last. On 2026-11-02 (M4 Max, Chrome 156, ANGLE on Metal) every case was
identical in every pixel at 640x360 and 1280x720, except Mix 0.5, about 22% of pixels one
level apart (an 8-bit canvas against rmtest's rounded float framebuffer). Its negative (a
cycling case one frame short) scored 55.3% and failed, and five port mutants failed it too:
DitherIndex through the kit's float `set()`, the swap partner rounded instead of floored,
the one-pole's step ×1.5, Knuth's weights swapped and the cycle's step snap at 0.3.

Headless, the page loads with no console message on Chrome's Metal backend. On SwiftShader
the Adaptive palette's synchronous read-back draws four "GPU stall due to ReadPixels"
performance warnings, which is the read-back working as the plugin's does.

**v0.1.1's changes are not ported.** The repeat guard, the once-an-instant Adaptive and its
idle skip are not in `demo/plugin.js`: the page draws each frame once, so none can arise
there (the idle skip would change no pixel anyway). Nor are the Arena presets: they are
Resolume's menu, not a control.

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): C64 Demo, Game Boy,
Teletext, VGA Adaptive, Fire Cycle and Beat Cycle. Ledger keyed `RM01`
(`arena_presets_embed(ramdac_core … RM01)`).

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake` compiles that in, so
  commit both: the build needs nothing but CMake. verify.sh's "Arena presets" step runs the
  kit's `build . --check` and fails if the XML is stale; it is skipped loudly when the kit
  is missing (`ARENA_PRESETS_KIT` overrides the path).
- **Values are slider positions (0..1), as the host stores them.** Cycle Rate is
  60·v² steps a second (Fire Cycle 0.2582 = 4 a second; Beat Cycle 0.129 with Cycle Sync
  Beat = 1 a beat), Adapt is 4·v² seconds (VGA Adaptive 0.274 = 0.3 s, the default).
  Choices are written by option NAME ("Commodore 64", "Dot Diffusion", "Ping-Pong"),
  looked up in `presets/arena-schema.json`, never by position.
- **`keep` (no preset touches them):** Mix, Freeze, Swap, Alpha, Swap To, Swap Style and
  Arena's Opacity. A Swap left above 0 therefore masks the preset's palette with Swap To's.
  The About block is text and buttons: never carried.
- **Flashing.** Fire Cycle steps 4 a second over 8 entries (a wrap every 2 s), Beat Cycle a
  step a beat, Smooth. Keep any new cycling preset at least that gentle; the user guide's
  note covers the rest.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control
  list into `presets/arena-schema.json` (redo it when a control changes); `check` and
  `shots` need Arena restarted on the new build, because it reads the preset folder once,
  at startup.
- **The install:** the constructor calls `installBundled` once per process, only inside
  Arena or Avenue. It replaces only a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks: keep the names stable.
  `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never
  here.
- In Arena 7.29 on macOS all six were listed, recalled exactly and drawn as stills, never
  watched moving.

## Not done

- **In Resolume, only driven through REST on macOS, and through the Windows gate's
  still.** On macOS, v0.1.1's presets were checked in Arena 7.29 (above); the repeat guard,
  the idle Adaptive and the GL state are proven by the harness against what Resolume does,
  not watched in Arena. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped).
  - On Windows v0.1.0's release build passed the fleet's Arena gate in Arena 7.27.1 on win-lab
    (llvmpipe, no GPU), twice (2026-11-02): 9 passed, 0 failed, 1 skipped, all 27 controls
    as declared, 15 of the plugin's moving a still (7 under a precondition: Adaptive for
    Colours, a half or whole swap for Order, Swap To and Swap Style, Forward for the cycle's
    range and blend). Adapt, Cycle Rate, Cycle Sync, Freeze and Alpha are declared inert
    there, and Custom, a text control, isn't probed. The expectation is plugin-bench's
    `arena/expect/ramdac.json`; change it in the same commit as the controls.
  - `tools/wincheck.ps1` had never run until the first release dispatch (2026-11-02), and it
    failed there on a check still asking for slitscan's `Mode` and `Scan Time`. The DLL
    was fine. A copied check is only adapted once it has run.
- No Preset control; the six Arena presets are above. The browser demo is above too.
- **Adaptive's read-back is still a synchronous `glReadPixels` every frame** it computes,
  idle frames included. An asynchronous (PBO) read-back would stop the stall but add a frame
  of palette lag.
- **Not built:**
  - several cycle ranges at once;
  - Floyd–Steinberg proper (serial both ways);
  - a PBO read-back a frame late for Adaptive (above);
  - unclamped dot diffusion.
- **Open questions for Allan:**
  - whether to fix Dot Diffusion's tone (above);
  - whether the fleet should settle on one C64 table (Pepto 2001 or nesolume's);
  - several CRNG ranges with their own rates;
  - whether Adaptive's default Adapt should be shorter than 0.3 s for strobing clips.
