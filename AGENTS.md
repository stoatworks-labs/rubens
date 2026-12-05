# AGENTS.md: Rubens

Read this before changing the duct, the holes, the flames' accounting, the plume or composite
shaders, the Over's alpha, the fallback, the device menu or the clock. `CLAUDE.md` has the
commands; the spec is `~/Projects/resolume/specs/SPEC-rubens.md` (its As-built section records
where this repo departs from it).

## Status

**v0.1.0, 2026-11-16; public at `github.com/stoatworks-labs/rubens` from 2026-11-18.**
`OXBOW=… tools/verify.sh` passes on this Mac (Apple
Silicon, macOS 26) against a fresh universal Release build: every check at 1280x720 and
320x180, five on Apple's software renderer (six from v0.1.3), `--offline` with no GL context, the pipe for both
plugins, 15 of 15 negative controls (16 from v0.1.2), 25 of 25 mutants, 14 of 14 controls alive in the sweep
for each plugin, oxbow reading and rendering both bundles with devices disabled. **In Resolume
only briefly** (2026-11-18): the fleet's Arena gate on win-lab (Arena 7.27.1, llvmpipe, no sound
device) passed 15 of 15 with 4 skipped, on a pre-tag build and again on the v0.1.0 zip, and Arena 7.29.0 on this Mac, driven over REST in a new
composition, registered both, showed every control, kept a half-transparent clip's alpha right
in the Over, and, re-tested 2026-11-19 with `Beat 001.wav` below (the first run's `Beat 001.mov` has no audio
stream), moved both plugins' flames on Resolume's Composition FFT: the Over's median flame 115 px at rest,
101 px at the defaults, 82 px at 150 dB (README, "In Resolume"). **No live audio device ever opened**, by rubens or by earshot; Audio Input stayed
on None (host FFT). Windows builds come from CI (MSVC). earshot is a snapshot of `github.com/stoatworks-labs/earshot` at
`02306da`, unpatched.

**v0.1.1, 2026-11-19: Resolume's FFT reaches the lowest band.** In v0.1.0 (earshot `8124191`)
the 40-160 Hz noise band got no host bin: earshot read Resolume's 64 bins as spread to 22.05 kHz,
bin j centred at (j + 0.5)/64 of it, and gave each bin whole to the band holding its centre, so
bin 0 (172 Hz) went to 160-640 Hz. Arena 7.29.0's bins were then measured on this Mac
(snowglobe's agent, SW Hostprobe; earshot's AGENTS.md, "Resolume's 64 bins, measured"): linear,
375 Hz a bin, 0-24 kHz (the 48 kHz engine, also for a 44.1 kHz clip), magnitudes, mono
(L + R)/2, a new spectrum about every 43 ms. earshot `02306da` shares each bin among the bands
it overlaps and defaults to that law; rubens overrides `SetSampleRate` and hands the rate to
earshot on the render thread (`AudioInput::SetHostRate`, logged once per change). FFT Law keeps
its options and its default, Linear Mag, which is the measured law; the Log options stay for
hosts nobody has measured. `rutest --arenafft` builds Arena's bins from audio and fails 0 of 10
against `8124191`; two new negative controls (15 in all). Arena 7.29.0 on this Mac, pre-tag
universal build: both log "host audio at 48000 Hz"; Over 115 px at rest, 103 (min 60) at the
defaults, 81.5 at 150 dB, cleared 116; source 142, 134 (min 122), 123.5. Same as v0.1.0 within
scatter, as expected (the fix moves the kick into 40-160 Hz, it doesn't add level; flame height
can't tell the bands apart). `Bass 001.wav` still moves nothing: -37 dBFS RMS mono, and under
160 Hz 19 dB below its own 160-640 Hz, so it's no bass test. The release's own notarised
bundles: Over 115.5 / 101.5 (min 60) / cleared 116, source 142 / 134.5 (min 115); at 150 dB
the Over's median scatters run to run (60 here, 81.5 pre-tag). win-lab gate on the v0.1.1 zip's
DLLs: 15 passed, 0 failed, 4 skipped (a first run's last step hung while the Mac slept; re-run).

**v0.1.2, 2026-12-03: one Audio section in Arena** (issue #1). Arena starts a new section each
time the group changes from one control to the next, and the FFT buffer (`PT_AUDIO`, "Audio",
group Audio) was the last control, after View, so Arena showed a second Audio section holding
only Resolume's source picker. `PT_AUDIO` now follows `PT_VOLUME` (host index 5, both plugins).
Names and groups are unchanged and Arena keys saved values by name, so v0.1.1 compositions keep
their settings. `rutest --names` fails if a group's controls aren't adjacent (it does on v0.1.1's
order), with a negative control for it (16 in all). marbling and snowglobe had the same split
and were fixed in their own 0.1.2.

**v0.1.3, 2026-12-05 (unreleased at writing): Resolume's habits, and Arena-native presets.**
Constructors list no devices and do nothing slow (`AudioInput::Prepare()` from the first InitGL
lists the devices once per process, computes the fallback's gains and makes earshot); repeat
draws stay put (the clock's repeat guard, and the fallback no longer zeroes its levels on a
draw with no time passed); the device backlog is capped at 0.25 s a frame; a resolution
governor keeps a software renderer responsive; `ScopedGLState` covers far more and wraps InitGL
and DeInitGL; Diag makes its folder by mkdir(2). Eight presets in Resolume's own menu (*Arena-
native presets*, below). `tools/verify.sh` all green on this Mac against a fresh universal
build: 20 checks on the GPU (`construct`, `repeat`, `govern` and `stall` new), **six** on
Apple's software renderer (`govern` added), `--offline`, the pipe with a repeat-3 comparison,
16 of 16 negative controls, 25 of 25 mutants, 14 of 14 controls alive for each plugin, oxbow,
and the "Arena presets" step. In Arena 7.29 on this Mac, over REST only: both loaded, all eight
presets listed and recalled exactly (`arena_presets.py check`), each drawn as a still on a test
picture (`arena_presets.py shots`); the Mac rig plays no sound, so the stills cannot show
anything audio-driven (Textbook Dips draws like the defaults there). Nothing else of v0.1.3 was
watched in Arena. v0.1.3 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 8 presets exactly; the gate passed 15 checks and failed none (4 skipped).

## The idea

**The music moves a piston; the propane in the pipe resonates; each hole's flow goes as the
square root of the pressure across it, outward only, into its flame; and the hot plumes above
the flames bend the light from what is behind them.** Audio drives the mechanism, never a
parameter wobble. The pressure at each hole is the sum of the duct's modes plus a closed-form
remainder; the hole's flow is integrated from that pressure every sample; a flame's length is
its low-passed outward flow over the quiet flow, times Flame. Everything the picture shows
moving (the standing wave, the dip, the gulping, the flare, a note off resonance doing
nothing) comes out of that chain.

## What the literature settled (the spec has the claim-by-claim table)

- **Confirmed** [GGD]: a plane-wave duct, rigid cap, loudspeaker; the holes are acoustic
  masses that push the resonances up, most at the lowest modes, so flame spacing exceeds c/2f
  there. Here: ω_n² = ω_H² + (nπc/L)², checked against their Table II (4.4%, 2.6%).
- **Corrected**: "end correction" in the IDEAS bullet. A closed–closed duct has no open end;
  the end corrections that move the resonances are the holes' (Rayleigh's 0.8217 r [BS]).
- **Confirmed second-hand** (Ficken & Stephenson via [Gee] and [GGD]; F&S itself paywalled):
  the √Δp Bernoulli efflux, normal operation tallest at pressure nodes, and the reversal with
  gulping at low gas pressure or loud sound, attributed by F&S to the swing exceeding the
  static pressure.
- **Contradicted as stated, derived instead**: the IDEAS bullet put the flare where the swing
  equals the overpressure. In the √Δp outward-only model that is where gulping **begins**
  (a = 1, flame still 10% short); the flare (mean outflow back to quiet) is at **a\* = 4.33**.
  No source states a crossover; [GGD] and [Gee] call the reversal not fully explained. It is
  tested as a property of this model and labelled derived.
- **Replaced**: "needs pitch". The waveform tap carries strictly more; pitch is not used.
- [GGD]'s and [Gee]'s citation of "C. Stephenson" is wrong: the publisher gives Francis C.
  Stephenson. Crossref dates [Gee]'s POMA volume 2010 (the talk was 2009).

## Decisions taken without asking (the brief says decide and write it down)

- **Identity.** `SW Rubens`, `RU01`, source, `com.stoatworks.ffgl.rubens`; `SW Rubens Over`,
  `RU02`, effect, `com.stoatworks.ffgl.rubens.over`; harness `rutest`. One OBJECT core, an
  `isEffect` flag (haze's shape). The source has Backdrop and no Mix; the Over has Mix and no
  Backdrop. The About block last.
- **earshot, snapshotted, not a submodule.** `external/earshot/` is `git archive 02306da` of
  earshot (`github.com/stoatworks-labs/earshot`), with `SNAPSHOT` saying so and "Patches: none" (verify.sh
  fails if that line changes). Configured with `tapRate = 16000` (the tap's 6.4 kHz cutoff is
  above the duct's 2.78 kHz cut-on, and the duct's cost is per sample), `maxChannels = 2`, four
  bands with edges {40, 160, 640, 2560, 8000} Hz (used by the fallback only).
- **The duct.** Closed–closed (the piston is a moving rigid wall), modes cos(nπx/L) from n = 0
  up to the first cross-mode cut-on f_c = j′₁₁c/(2πa): **35** for the default tube (n = 0…34;
  the spec said 34, miscounting n = 0), at most 64. The holes as a uniform shunt (each an
  inertance plus the jet's small-signal resistance 2P₀/q₀), the walls' Kirchhoff loss per mode
  [BBN]. Each mode is a 3-state linear system (a, y, w) discretised exactly (matrix
  exponential, ZOH on v) in double.
- **The left-out modes' remainder.** Truncating at f_c drops each high mode's quasi-static
  response, which the low-frequency amplitude needs: the cap's pressure was 2.6% off at 20 Hz
  and the piston's response had spurious zeros. Added, in closed form:
  p += R(x)·dv/dt, R(x) = (2ρL/π²)[S(θ, a) − Σ_{n=1}^{N−1} cos nθ/(n² + a²)],
  S(θ, a) = π cosh(a(π − θ))/(2a sinh πa) − 1/(2a²) (a → 0: π²/6 − πθ/2 + θ²/4),
  θ = πx/L, a = ω_H L/(πc); dv/dt as a first difference at the tap rate. With it the cap is
  within 2.3e-5 of the shunted line's wave solution below 400 Hz (check (2c)).
- **The holes.** M q̇ = (P₀ + p) − K q|q| per hole, backward Euler solved in closed form, two
  substeps per sample; the tube's mean pressure held at P₀ (a stiff regulator). The duct sees
  the holes only through the linearised shunt; the nonlinear flow does not feed back (Not in
  0.1.0).
- **The flames.** Fuel is the outward flow only, max(q, 0), low-passed per sample, τ = 50 ms.
  Length = Flame × fuel/q₀ [SHUN]. Aeration is the low-passed fraction of time gulping. Flame
  is the quiet height **at the current Gas**, so Gas moves the dip/flare balance without
  relighting the stage.
- **The plume.** An axisymmetric Gaussian column per hole (shape a look); its line-of-sight
  integral closed-form; ∇P by central difference over two pixels and the backdrop at
  `here + Distance·∇P` (schlieren's). The plume pass sums at most ±16 holes around a pixel.
- **The Over's alpha** (premultiplied): A = 1 − (1 − a_clip)(1 − a_tube)(1 − a_flame), a_flame
  the flames' brightest **encoded** channel; then A = max(A, the output's brightest encoded
  channel), so the result is always a valid premultiplied colour (without the lift a flame
  over a transparent clip came out 0.287 above its alpha). Mix 0 returns the clip by
  texelFetch, bit-exact. The source's alpha is 1.
- **The lamp** (spasis's states, earshot's): green Running; steady red Silent (the flames
  then burn at their quiet height: silence is no swing); blinking red Missing or Failed (the
  host FFT drives meanwhile); blinking amber Opening; amber Closed with the host's FFT. It is
  drawn last, over the flames' light, and slides in from the frame's edge when the housing is
  off it (Field narrower than the tube). The spec's "Silent: dark tube, dim pilot" was dropped:
  a red lamp says it without hiding the tube.
- **The device menu** (spasis's rule, woofer's wiring): "None (host FFT)" = 0, "System
  default" = deviceKey("(default)"), each device by deviceKey(name), "(none)" spares, 16 in
  all; a key not met in this process asks earshot for a name that cannot match, so it says
  Missing (never the default); the list is taken by the first InitGL in the process
  (`AudioInput::Prepare`; later instances copy it, no OS call) and again by Rescan, never by a
  constructor (to v0.1.2 every constructor listed); `selectDevice` only when the value
  changes. Until Prepare the menu is placeholders (the fixed entries and "(none)"), and a value
  the host restores before then is held (`wanted`) and applied by Prepare.
- **The fallback.** Band-limited noise per band (a deterministic xorshift through a 2-pole
  band-pass, normalised to unit RMS once), its amplitude ramped across the frame from the
  band's last level to this one, levels clamped to [0, 1]. The levels are earshot's host bands:
  each Resolume bin shared among the bands it overlaps (earshot 0.1.1), so on Arena's 375 Hz
  bins the 40-160 Hz band is √0.32 of bin 0 and 160-640 Hz √(0.57 b0² + 0.71 b1²). A kick and a
  bass line both live in bin 0; 64 linear bins cannot tell them apart.
- **FFT Law (v0.1.1).** Kept, default and ids unchanged: Linear Mag is Arena's measured law;
  Linear Power and the Log options remain for hosts nobody has measured (in Arena the Log ones
  read every band from the wrong bins). The host's rate comes from FFGL `SetSampleRate` (an
  atomic, read on the render thread; the SDK's own `sampleRate` member is uninitialised until
  the host calls it), 48 kHz until then. FFGL PluginInfo's minor version stays 0, 1: a saved
  .avc names the plugin by its four-character id.
- **Volume** is the SPL (dB re 20 µPa, RMS) a full-scale sine would make as a travelling wave
  in propane: v₀ = √2·p_ref·10^(Volume/20)/(ρc). Typed in the harness and checked to 1e-6.
- **Workflows only once public.** BRIEF.md asks for ci.yml and release.yml; the machine's rule
  is GitHub Actions on public repos only. Until it was public rubens shipped none, so nothing
  could run by accident; `ci.yml` and `release.yml` came with the public repo (mirrorball's,
  in haze's shape for two plugins, with woofer's `wincheck.ps1`). The software-renderer subset
  stays in verify.sh: a runner's GL is not Apple's software renderer.

## Defaults

Scaffolded at Volume 128 dB, Gas 30 Pa, Flame 8 cm, Field 1.8 m. Resolume's bundled demo
clips with their own music (`/Applications/Resolume Arena/media/AV`: Bass, Beat and Synth
001–006, each a `.mov` with its `.wav`; and Shop74's 15 clips, fed the Beat stems) went
through the Over with `--pipe --fps 30 --wav`, one still per clip at frame 140, as contact
sheets; the source was fed the same stems with `--wav` (stills, `--film` strips, and a Gas ×
Volume grid of how far each moved the flames). At the
scaffold's defaults the music moved the flames **1.1%** at most: invisible.

Now **Volume 145 dB, Gas 3 Pa, Flame 20 cm, Field 1.9 m** (Length 1.524 m, Pitch 2.2 cm, Hole
0.92 mm, Shimmer 0.5, Distance 6 m, Tube Height 0.2, Exposure 0, Backdrop Grid unchanged; the
flames' half-width cut from 0.09 to 0.05 of their length, which read as a hedge at 20 cm). On
the Bass and Beat stems the kicks flare the flames by **70–85%** at their peak, with a 10–25%
spread along the tube in each frame: the standing wave reads. The Synth stems sit at −34 to
−42 dB with no low end and barely move; left so, because in a set the clips are layered and
the full mix plays, and because quiet high notes are exactly what a real tube ignores (ωM/R:
the holes' mass resists the swing).

**These defaults sit in the reversal regime for loud music**: at 3 Pa almost any beat swings
the holes far past a\* = 4.33, so the antinodes flare. The textbook dip (normal operation)
needs Gas in the tens of pascals or a quieter Volume. An open question below.

Shop74's clips with real alpha (Trinity_09, BattleWeapon_Tank_09, Ethnik2, OrganicMotions_06)
went through the Over: transparent stays transparent away from the tube and flames. The DXV
decodes are mostly premultiplied-consistent but not entirely (some pixels have a channel above
alpha); the Over treats its input as premultiplied.

## Cost

`rutest --bench` in the three verify.sh runs of 2026-11-16, this Mac's GPU shared with other
builds; GL_TIME_ELAPSED median after a 600-frame warm-up and 240 frames per configuration;
wall time includes the duct, earshot's `update()` and the upload. The last run (the one whose
summary is reported) first, the range over the three after it.

| | 720p | 1080p | 4K |
| --- | --- | --- | --- |
| source, GPU median | 1.39 ms (0.72–1.39) | **0.59 ms** (0.57–0.59; 3.6% of 60 fps) | 2.28 ms (2.28) |
| Over, GPU median | 0.80 ms (0.48–0.80) | **0.61 ms** (0.59–0.61; 3.7%) | 2.37 ms (2.37–2.39) |
| wall per frame | 1.9–2.4 ms (1.5–2.4) | 1.6 ms (1.6–1.7) | 3.5–3.6 ms (3.5–3.7) |

160 holes (3 m at 1.9 cm): 0.62–1.18 ms GPU at 1080p. The duct alone: 7.5–7.7 ms per second
of audio (0.13 ms a 60 fps frame) for 69 holes and 35 modes. 720p measuring above 1080p is
the shared GPU's clock state, not the shaders: 720p doubled between two runs of the same
build.

## The traps actually hit

- **`--fps` was both a check and an option.** `rutest --fps` (the frame-rate check) collided
  with `--fps N`; the check is `--rates`.
- **`--set` takes the host's 0..1, not the unit.** A sweep that typed `Gas=3` set the top of
  the range every time and every render came out the same. Convert with the control's map.
- **zsh**: no `PIPESTATUS`, and `set -- $c` does not split words. Every script is bash.
- **ffmpeg in a `while read` loop eats the loop's stdin** (`-nostdin`), and SpaceUniverse_04 has
  only 121 frames (`-stream_loop -1`).
- **The lamp vanished under the flames' light**: it was drawn before the flames' screen blend.
  It is drawn last now, and `--device` (b2) reads it with the housing off the frame.
- **The Over's output was not valid premultiplied colour**: the flames' light added to a
  transparent clip came out 0.287 above its alpha. Fixed by the coverage term and the lift;
  `--alpha` counts pixels with a channel above alpha (must be 0).
- **Modal truncation looked fine at the resonances and was wrong between them.** The
  impulse-response check (1) compares the duct with itself in the frequency domain, so it
  could not see the missing modes; only comparing the amplitude with the shunted line's wave
  solution did (13% near f_c, 2.6% at 20 Hz, zeros at the piston). Hence the remainder and
  (2c). (2c) compares each end against the larger end's magnitude, because p(0) has true zeros
  where a relative error means nothing, and stops at f_c/2: above it, near the first mode left
  out, the truncation is 0.13 and 0.71 off, by construction.
- **Mode 3's flame period is 1% from the closed form, and that is the duct, not the
  picture.** At low Q the neighbours mix in; the duct's own pattern period is 0.5027 m against
  √(f_H² + f_n0²)'s 0.5080. The check reads it at Gas 3 Pa, which sharpens the mode.
- **The crossover lands at 4.43, not 4.33**: the holes' slug inertia leaves the flames ~0.6%
  under g(a) even at 5 Hz, and g's shallow slope near a\* turns that into +2.4% in a.
- **The gulp fraction acos(1/a)/π has an infinite slope at a = 1**, so `--orifice` (2b)
  compares only at a ≤ 0.9 or ≥ 1.2.
- **A mutant containing `||`** broke mutate.sh's `|`-separated table (conway's trap); that
  mutant was replaced.
- **sweep.py split "Source on GitHub event" wrongly** reading `--list`'s columns; it now
  matches on the kind column.
- **The bench's 720p is erratic on a shared GPU**: a 600-frame warm-up at 1080p, then 240
  frames per configuration, helps; it still wanders.
- **The software renderer is slow enough to fail a wall-time limit**: `--device` (d) allows a
  frame 100 ms while a device opens and Apple's software renderer took 113 ms. `--device` is
  left out of the software subset; it is state and one lamp colour, rasteriser-independent.
- **verify.sh's build was incremental**, so its "no warnings" step saw only recompiled files.
  It now clears the build directory unless `KEEP_BUILD=1`.
- **verify.sh filtered away the evidence of each caught mutant**: it kept only "ok … fails
  against the mutant", which a GLSL mutant that stopped the shader compiling would also print.
  It now keeps the check's own FAIL line under each mutant.

### earshot, as a consumer found it (nothing patched)

- **`feedBegin` sets the state Running and the source Device.** Under the harness the lamp is
  green and the tap path runs exactly as for a device; a check that wants the host path must
  feed nothing (`--host-fft`).
- **The tap holds back ~12 samples** of the resampler's lookahead: one second fed gives 15988
  samples, not 16000. It is chunk-invariant (Kaiser sinc at exact fractional positions), so
  `--rates` is bit-identical; a check that counts samples must allow for it.
- **`listDevices()` and `selectDevice(name)` both start CoreAudio** (`ma_context_init`), the
  second even for a name that cannot match: the backend's `open` initialises the context
  before it looks the name up. The `Engine` constructor does not. `RUBENS_NO_DEVICES=1`
  therefore gates both `Refresh` and `Select`: without the second, an oxbow run of a
  composition with a saved device name would talk to CoreAudio. From v0.1.3 `Select` also
  waits for the list: before Prepare it only records the value, since resolving a key would
  start earshot's worker before InitGL. Found by reading earshot
  (`src/Miniaudio.cpp`), not by a prompt.
- **Resolume's FFT buffer is always there**, so with no device chosen earshot's source is Host
  and the lamp is amber, not dark: amber is the normal state.
- **Any `selectDevice` ends a `feed()`** (woofer found it; confirmed): select only when the menu
  value changes.
- **The scripted backend delivers on its own thread**: the first frame after Running can have
  read no samples. `--device` (b) waits 30 ms before it renders.
- **Host band levels are not bounded by 1** (woofer's finding): clamped.
- **`configure()` takes effect at the next `update()`, and a second `configure()` before it
  replaces the first** (`config()` is the applied one, not the pending one). v0.1.1's first cut
  set the host's rate with one configure and FFT Law with another in the same frame, built from
  `config()`: the law's, the later, carried the old rate, and at 44.1 kHz earshot kept 48 kHz.
  `--arenafft` caught it. Now `Pull` builds one configure from the law and the rate together,
  and `--arenafft` (since after the v0.1.1 tag) also changes both in one frame, then each alone,
  in both orders; the first cut's wiring fails 3 of those 4.
- `update()` runs all of earshot's analysis whatever is read; rubens reads only the tap and the
  bands. Its cost is inside the bench's wall time, not measured separately.

### Resolume's habits, found for v0.1.3

Each fails its check on v0.1.2's code (the fix agent's old-vs-new runs).

- **Constructors listed CoreAudio devices.** v0.1.2's `AudioInput` constructor enumerated the
  devices, ran the fallback's 280k-step noise-gain loop and made earshot: 1.22 ms for the first
  SW Rubens, a CoreAudio enumeration per instance. Arena constructs instances it never renders
  (its plugin scan among them), and slow or OS-touching constructors are the pattern that
  crashed Arena in eidophone's testing; Arena 7.29 also deletes the SDK's prototype
  mid-instantiateGL behind a slow constructor. Now all three happen in `AudioInput::Prepare()`,
  from the first InitGL, once per process: 0.04-0.10 ms. `--construct` must time the
  process's FIRST constructors, so verify.sh runs it first. **Rules:** never start a thread
  from a plugin constructor or a static (dlclose runs under dyld's loader lock); do slow one-time work in the
  first InitGL. The constructor's
  one disk touch is `installBundled` (the presets), and only inside Arena or Avenue.
- **The fallback dimmed on repeat draws.** Resolume draws an instant more than once; a frame
  with no time passed zeroed the band levels, so the next frame's ramp restarted from silence
  (`--repeat`: 24,309 bytes off, flames up to 0.56 cm low, host FFT only). The levels now stay.
  The clock's repeat guard (the fleet's: `kRepeatSeconds` 0.0005, `kMaxRepeats` 8, then a
  stopped clock and every draw counts again) redraws without advancing clock, audio, tube or
  shimmer.
- **A stall cost a frame.** The tap backlog a frame takes was a second; after a pause the next
  frame ran 7,988 samples of the longest, finest tube (17 ms). Capped at 0.25 s (`--stall`).
- **The host's GL state** was left changed in 39 places across InitGL, frames, a Rescan and
  DeInitGL. `ScopedGLState` (`GLState.h`) now saves and restores the program, texture units
  0-3, draw and read framebuffers, renderbuffer, pack/unpack state and buffers and the blend
  equation, and wraps InitGL and DeInitGL too (`--state`).
- **The software renderer took seconds a frame** (Apple's: 1.5 s at 640x360, 13.9 s at 1080p).
  The **governor** (`chooseDivisor`, `readTimer`) times the passes with GPU timestamps, read
  only when the GPU says they are ready, never waited on; above 40 ms it picks a power-of-two
  divisor that fits 20 ms, draws the composite into `coarseOut` (RGBA8) and blits it up. The
  first draw in a process is at 1/8 (the probe); on a GPU full resolution by frame 2-4 and then
  byte-identical to the governor off; the Over at Mix 0 stays at full resolution. Traps:
  **Apple's software renderer has no GL timestamp queries** (counter bits 0), so there the
  governor times wall time after `glFlush`; **WebGL2 flags `glGetQueryiv(GL_TIMESTAMP)` itself
  as an error**, so the query is gated on the GL_VERSION string (no "OpenGL ES", no "WebGL");
  **nested GL_TIME_ELAPSED queries are illegal** (`--bench` wraps each draw in one), hence
  timestamps.
- **Diag's folder came from a shell** (`mkdir -p` through `std::system`), which failed on a
  quote in the path. mkdir(2) now.
- **The device menu is placeholders until InitGL.** A composition saved with a device restores
  its value before the list exists; Select holds it and Prepare applies it. `--device` covers
  the order; **restoring such a composition in Arena is untested** (open question 7).
- **Flagged, not fixed:** one instance drawn at two sizes reallocates the plume buffer on every
  draw. Whether Arena ever draws one instance at
  two sizes is unmeasured.

**Harness flags (v0.1.3):** `--repeat N` draws every frame N times at the same host time (as
Resolume's preview, output and thumbnails do); `--governor` turns the shipped governor on,
**off in every other check and render** (`SetGovernorForTest`), so every picture is full
resolution even on the software renderer; `--frametime` is a mode, each frame's wall time to
`glFinish` at `--size`/`--set` on whichever renderer `RUTEST_RENDERER` picks (first, median,
worst, worst after the first, last divisor). New checks: `--construct` (first and later
constructors under 1 ms, no device listing, no log folder; the first log line makes a nested
folder through a quote), `--repeat` (three draws an instant byte for byte one, feed and host
FFT, both plugins), `--govern` (GPU: frames 30-59 at 1/1 and frame 59 0 bytes off the
governor-off picture; software: the worst frame after the first under 400 ms at 640x360 and
1920x1080, Shimmer 1, the harness's own clear and readback included), `--stall` (after 1.5 s
queued the next frame takes at most 4,000 tap samples, 160 holes). verify.sh also compares
`--film 40 --repeat 3` with `--film 40` byte for byte for both plugins, host FFT and WAV.

## Verified, and assumed

Verified, by `tools/verify.sh` on 16 November 2026 (numbers in README's Status): every claim
there, at 1280x720 and 320x180 on this Mac's GPU, five picture checks again on Apple's
software renderer; the physics checks with no GL context; the negative controls and mutants;
the sweep; both bundles universal, signed ad hoc, read and rendered by oxbow. Again on
2026-12-05 for v0.1.3, with `construct`, `repeat`, `govern` and `stall` added, six on the
software renderer (`govern`), the repeat-3 pipe comparison and the "Arena presets" step.

Assumed: propane at 20 °C filling the tube ([GGD] measured it warmer: 256 m/s); C_d = 1; P₀
held by a stiff regulator; holes uniform over the whole length (theirs start 12 cm in); an
ideal velocity piston; mode 0's thermal-only loss; the flame's 50 ms response; Flame
normalised to the current Gas; the plume's shape, the shimmer and the flame colour (looks);
Gas and Volume calibrated against nothing; Resolume's FFT levels anywhere near 0..1.

Not done: loading it into Resolume; a live device; a Windows build; a user guide, presets, an
OpenFX port, a browser demo.

## Would this hold on another rasteriser, at another raster?

One line per check.

- `--resonance`, `--orifice`, `--offres`: no GL; IEEE double on the CPU; run by `--offline`.
  Tolerances from the model (1e-4 against 1.4e-6; 1e-9 for exact algebra; 5% for [GGD]'s own
  4.4%; 2% for a ring-down over 13 windows).
- `--arenafft`: CPU state (the fallback's band levels, earshot's rate); the bins are built in
  double by the harness's own radix-2 FFT. The tone's shares are exact algebra on the bins
  handed over (1e-4 for float); the loop's margins are 13x against a 4x bound.
- `--crossover`, `--rates`, `--fallback`: read the flame lengths the plugin uploads (CPU
  state), not the picture. `--rates` is bit-exact anywhere IEEE double is.
- `--spacing`: the flame heights are light-weighted column means off a flames-only render,
  each pixel weighted by its overlap with a one-pitch band; the period by least squares.
  1.5% = one hole pitch over the tube's length. Passes at 320x180 (0.15%) and on the software
  renderer.
- `--refraction`: P read as float from the plugin's own pass (1e-3 of its peak); the
  displacement within 0.1 px + 2% (the central difference over two pixels), only where columns
  are ≥ 8 px wide. The clip read-back within 0.02 px: five steps of the 8-bit sub-texel weight
  common to GPU bilinear filtering; a rasteriser with coarser weights would need it revisited.
  Passes at both rasters and on the software renderer.
- `--alpha`: Mix 0 bit-exact by texelFetch (no filtering anywhere on that path); the
  transparent clip within 1e-5 on RGBA32F; premultiplied validity at 1e-4. Passes on the
  software renderer.
- `--device`: state, and the lamp's colour read off the picture at its known position against
  colour codes with slack; one wall-time limit, which the software renderer's speed breaks (not
  run there).
- `--resize`: bit-exact, same context only; elsewhere the claim is the same frame, not the same
  bits.
- `--clock`: CPU double; `--state`: GL queries; `--names`, `--cues`: no GL.
- `--construct`: wall time against a 1 ms bound (µs measured: 20x margin), a device-listing
  count and the file system; no picture. Must be the first plugin the process makes.
- `--repeat`: byte for byte, same context; the guard is on host time, not pixels.
- `--stall`: a sample count (exact), not a time.
- `--govern`: on a GPU, byte for byte against the governor off once the divisor is 1 (any
  renderer with timestamps should get there; how fast depends on when its queries come back);
  on the software renderer a wall-time bound (400 ms against ~0.27 s), which a slower machine
  could break, as `--device`'s did.

## The negative controls and mutants

`rutest --negative`, 16 wrong models, each must fail its check:

| check | wrong model |
| --- | --- |
| `--resonance` | the modes without the holes' shunt |
| `--resonance` | the piston's forcing halved |
| `--orifice` | a linear efflux (q = Δp/R): no square root |
| `--offres` | the modes without the holes' shunt |
| `--crossover` | the flames burn the signed flow (inflow subtracted) |
| `--crossover` | a linear efflux |
| `--spacing` | the modes without the holes' shunt |
| `--rates` | the flames follow their fuel once a frame, not once a sample |
| `--fallback` | the fallback reads the (empty) tap |
| `--arenafft` | Resolume's bins filed whole under the band holding each one's centre (earshot `8124191`'s rule): the 40-160 Hz band gets none |
| `--arenafft` | the host's sample rate never reaches earshot |
| `--device` | menu values are positions, not keys |
| `--alpha` | the Over's alpha forced to 1 |
| `--refraction` | the deflection's sign flipped |
| `--names` | the FFT buffer moved back after View: the Audio group split in two (v0.1.1's layout) |
| `--cues` | every control ramped between keys |

`tools/mutate.sh`, 25 one-character mutants of the shipped code, each caught (a fresh arm64
build in its own temporary tree per mutant, 320x180, perl alarm 300 s):

| file | mutant | caught by |
| --- | --- | --- |
| Duct.cpp | the holes' end correction taken off the wall, + → − | `--resonance` |
| Duct.h | Rayleigh's end correction misread, 0.8217 → 0.8317 | `--resonance` |
| Duct.h | propane's sound speed misread, 246.59 → 246.69 | `--resonance` |
| Duct.cpp | the shunt's frequency from inertance plus pitch, * → + | `--resonance` |
| Duct.cpp | Kirchhoff's thermal loss with γ + 1, − → + | `--resonance` |
| Duct.cpp | the piston's drive on modes n ≥ 1 by 1/0.6, 0.5 → 0.6 | `--resonance` |
| Duct.cpp | the cap's pressure without the odd modes' sign, − → + | `--resonance` |
| Duct.cpp | the left-out modes' remainder by 3/2, 2 → 3 | `--resonance` |
| Duct.cpp | the quiet flow from 3P₀/ρ, 2 → 3 | `--orifice` |
| Duct.cpp | backward Euler's root scaled by 3/2, 2 → 3 | `--orifice` |
| Duct.cpp | gulping counted while the flow is outward, < → > | `--orifice` |
| Duct.cpp | the substeps' fuel summed, not averaged, / → * | `--crossover` |
| Duct.cpp | the flames' low-pass running away, − → + | `--crossover` |
| Rubens.cpp | Volume's peak velocity from √3 p_rms, 2 → 3 | `--rates` |
| Rubens.cpp | the lamp's blink always on | `--device` |
| Audio.cpp | a new menu choice ignored, == → != | `--device` |
| Audio.cpp | the host's band levels clamped to nothing, 1 → 0 | `--fallback` |
| Shaders.cpp (GLSL) | the column's √π misread, 1.7724539 → 1.8724539 | `--refraction` |
| Shaders.cpp (GLSL) | the column's deficit thinning as b^-2.5, 1.5 → 2.5 | `--refraction` |
| Shaders.cpp (GLSL) | the central difference over three pixels, 2 → 3 | `--refraction` |
| Shaders.cpp (GLSL) | the Over reading its clip against the displacement, + → − | `--refraction` |
| Shaders.cpp (GLSL) | hole i drawn at i / pitch, * → / | `--spacing` |
| Shaders.cpp (GLSL) | the flames' coverage combined with 1 + alpha, − → + | `--alpha` |
| Shaders.cpp (GLSL) | Mix 1 returning the clip untouched, 0 → 1 | `--alpha` |
| Shaders.cpp (GLSL) | the lamp slid in to nine radii, not two, 2 → 9 | `--device` |

## The sweep's honest list

`tools/sweep.py` renders every control at both ends for both plugins: 14 each, 0 dead, 0
barely alive. With `--bare` (no per-control context), **Channel** (needs a stereo WAV whose
channels differ) and **FFT Law** (needs the host FFT path) go dead; everything else acts on
the defaults. Audio Input and Rescan Inputs are not swept (they act on devices); `--device`
covers them.

## Open questions

1. **Which regime should the defaults show?** At Gas 3 Pa and Volume 145 dB loud music is in
   the reversal: antinodes flare. That moves, which is why it was picked on the demo clips;
   the textbook picture (dips at antinodes, normal operation) needs Gas in the tens of pascals.
   No source gives a working tube's overpressure or sound level, so neither is "right".
2. **Flame independent of Gas**: a real tube's quiet flames grow as √P₀. Kept normalised so
   Gas only moves the balance; it could be made physical.
3. **What alpha does Resolume hand an effect?** The Over assumes premultiplied input; the DXV
   demo clips are mostly but not entirely premultiplied-consistent. Needs a look in Arena.
4. **Modes stop at the (1,1) cut-on, 2.78 kHz.** A symmetric piston excites only axisymmetric
   cross-modes, whose first cut-on, (0,1), is 5.8 kHz; the 16 kHz tap (6.4 kHz cutoff) would
   carry the plane-wave modes up to there. Conservative as built.
5. **A pitch-driven end plunger** (Waetzmann's adjustable tubes) would be a second mechanism,
   not this one. Left out.
6. ~~**CI**~~: settled when the repo went public (2026-11-18): `ci.yml` and `release.yml`.
7. **A composition saved with a device, reopened in Arena (v0.1.3).** The menu is placeholders
   until the first InitGL, and the restored value is held and applied there. The harness
   checks that order; whether Arena keeps a value whose element isn't in the menu yet, and
   shows the right name once `FF_EVENT_FLAG_ELEMENTS` is raised, is untested.
8. **One instance drawn at two sizes** reallocates the plume buffer every draw (flagged in
   v0.1.3, not fixed). Matters only if Arena draws one instance at two sizes; unmeasured.

## Browser demo

https://rubens-demo.stoatworks-labs.com/ (2026-11-18), from `demo/`, deployed by
`wrangler.toml` (a Worker route: the zone is at Cloudflare's 100 custom domains, so
`rubens-demo` is a proxied AAAA `100::` record made through the API) and
`.github/workflows/deploy.yml` on every push to main. woofer's pattern, with mirrorball's two
variants (SW Rubens and SW Rubens Over on one page, `?plugin=over` for the Over).

- **It runs the plugin, it doesn't port it.** `demo/rubens-core.wasm` is `Rubens.cpp` and
  everything it calls (Diag, Controls, Duct, Audio, PassBuffer, Shaders), earshot's snapshot
  (every `src/*.cpp` but `Miniaudio.cpp`/`MiniaudioImpl.cpp`, with `NoCapture.cpp`: its own
  `EARSHOT_CAPTURE=OFF` build, so the module has no device backend at all) and the FFGL SDK's
  plugin classes, FFGLLog, FFGLShader, FFGLFBO, the screen quad, the scoped bindings and
  FFGLUtilities, compiled unmodified by emscripten (`demo/tools/build-wasm.sh`). The duct, the
  holes' jets, the flames, the fallback and earshot's resampler and tap are that C++. Left out:
  `SourcePlugin.cpp` and `EffectPlugin.cpp` (the registrations; the glue constructs
  `RubensPlugin(false/true)` itself) and, from v0.1.3, `ArenaPresets.cpp` (Resolume's preset
  folder means nothing in a browser; the constructor's `installBundled` call is compiled out
  under `__EMSCRIPTEN__`; `build-wasm.sh` and `check_shaders.py` both list it as skipped). The script fails if a `source/*.cpp` or an earshot
  `src/*.cpp` it doesn't list appears.
- **What is the page's**: `demo/wasm/glue.cpp` plays the host (constructs either plugin, reads
  its declarations back through the SDK so the panel is built from them, forwards
  SetFloatParameter, SetTime, the Audio buffer's elements and ProcessOpenGL as rutest's rig
  does, and hands the page the harness's accessors: holes, pitch, modes, f_H, cut-on, the
  flames' min/max/mean and each one, v0, tap samples a frame, earshot's state, the plugin's
  clock); `demo/wasm/gl_shim.cpp` takes five entry points: glShaderSource (refusing any text
  that isn't byte for byte one of the page's four assemblies of `demo/shaders.js`, then the
  kit's `port()`), glEnable/glDisable/glIsEnabled (GL_PROGRAM_POINT_SIZE, which WebGL2 lacks)
  and glTexImage2D (see the traps; from v0.1.3 it also passes the governor's RGBA8 `coarseOut`
  through), plus, from v0.1.3, no-op glQueryCounter, glGetQueryObjectiv and
  glGetQueryObjectui64v so the module links (never reached: the plugin sees a WebGL version
  string, skips the timestamp query and times wall time; the page runs the governor as
  shipped, unmeasured there); the host row; the read-outs' units, tooltips, the nine
  presets (in dB, metres, pascals and stops, through the plugin's own inverses via
  `ru_param_from`), the regime line, the status line and Diag's log from emscripten's memory
  file system (`RUBENS_LOG_DIR=/rubens/logs`). Off the panel: Audio Input, Rescan Inputs, the
  Audio buffer and the About block (the panel's note says so). Channel and FFT Law stay on it,
  with tooltips saying when each acts (a stereo file whose channels differ; "None (host FFT)").
- **The audio, never a device.** The page never calls a device API (`check_shaders.py` fails if
  a served file names getUserMedia, enumerateDevices or mediaDevices), the module cannot open
  one, and `ru_prepare` sets `RUBENS_NO_DEVICES=1` so `AudioInput::Refresh` never asks. The
  page never sends Audio Input either: SetFloatParameter on it calls `audio.Select`, which ends
  a feed. The host row's choices are rutest's: the track (`musicAt` and its five helpers copied
  from `tools/rutest/main.cpp` into the glue, held character for character by
  `check_shaders.py`, with kFeedRate and the `--host-fft` loop's lines), `--silent` (earshot
  goes Silent after 3 s, the lamp steady red) and `--host-fft` (nothing fed; the fallback on
  the synthetic spectrum, the lamp amber); plus a file of the visitor's, decoded by
  `decodeAudioData` in an `OfflineAudioContext` at 48 kHz (no output device), mono to both
  channels, fed through `ru_feed` and looped (rutest --wav plays once). Each frame feeds the
  samples up to the page's clock × 48 000. Nothing is played aloud. Every change of audio or
  of plugin is a new instance from time 0 (a feed lasts until a select, which nothing here
  calls), and the page's default is the track where the plugin's own is "None (host FFT)".
- **The clock.** The page sends seconds from frame deltas (capped at 0.1 s). Each new instance
  (load, a change of plugin or audio, Restart) is primed with five frames about a millisecond
  apart so the plugin's seconds-or-milliseconds vote settles before the first frame shown
  (mirrorball's fix): nothing is fed during them, so the flames start from rest and a paused
  page stands still. Until the vote settles the plugin's clock is the wall clock, and the
  shimmer's clock is the sum of its frame steps, so each instance's shimmer starts 3-4 ms on,
  never the same twice: two Restarts at the defaults differ in the plumes' noise (18,587 bytes
  at 640×360, up to 218 codes); at Shimmer 0 they are identical. rutest presets its clock and
  never takes those steps. On the host-FFT choice the fallback's band noise runs on the same
  clock.
- **The regime, said plainly.** At the defaults (Gas 3 Pa, Volume 145 dB) loud music flares the
  flames where the pressure swings most (rutest, 320×180, 330 frames of the track: 13.5-28.1 cm
  against a quiet 20; the page's frame at 5.5 s gives the same 13.45-28.11), the reversal
  Ficken & Stephenson reported as [Gee] relates it. The presets "Gas 30 Pa" (16.6-19.5 cm) and
  "Volume 130 dB" (16.2-19.8) are the right way up, chosen with rutest; Gas 100 and 300 Pa and
  Volume 120 and 125 dB barely move the flames. A line under the picture says so, and the
  status line reports which way round the last two seconds were. No default was changed.
- **Photosensitivity.** The page's note at the top gives the measured figures: at the defaults
  the page's own track measures 8 in xenon's flash check (over the line in a third of the
  picture, 2 over the whole frame), both presets 0, and the results on Resolume's demo clips;
  it names the presets, Silence and Pause as the way out and links the guide's "Flashing, and
  keeping it safe". No default was changed for it, and there is no open-paused rule: the page
  opens playing the track at the defaults. Embed mode (`?embed=1`) does
  not show the note.
- **Checked by `tools/verify.sh`** ("Browser demo's copies", `demo/tools/check_shaders.py`):
  the five GLSL pieces character for character and the order InitGL and `Assemble()` join them
  in for the four stages; every uniform set by the setter its type takes and nothing undeclared
  set (plume 14 by 14 calls, composite 22 by 23: MaxUV is set twice; `geometryUniforms( shader,
  ... )`'s calls are counted for each shader that calls it); rutest's track and host-FFT lines
  in the glue; no served file naming a device API; the hashes of every input the .wasm was
  built from (`demo/wasm/inputs.sha256`, 65 files at v0.1.3) and the SDK pin. Any change under `source/`
  or `external/earshot/` needs `demo/tools/build-wasm.sh` rerun and its outputs committed (mode
  644).
- **Compared with rutest, once (2026-11-18), by `demo/tools/crosscheck.py`** (in the repo;
  nothing runs it by itself: it needs Chrome, cdpshot and a built rutest). Headless Chrome on
  the real GPU (ANGLE on Metal), the page paused, the settings applied, Restart, then N presses
  of Step (800 N samples fed, the clock at N/60); for the Over, Mix 0 hands the clip back so the
  canvas is the exact input frame; `rutest --pipe --fps 60 [--over]` gets that frame (black for
  the source) N times with the same host values, and its last frame is compared. Apple M4 Max,
  640×360 (691,200 colour values a case):

  | case | clip | N | colour values off | max |
  | --- | --- | --- | --- | --- |
  | source, Shimmer 0, the track | scene | 330 | 11 | 1 code |
  | Over, Shimmer 0 | scene | 240 | 1,668 | 1 code |
  | source, Gas 30 Pa, Dots, Shimmer 0 | scene | 300 | 3 | 1 code |
  | Over, 130 dB, Distance 15 m, Mix 50%, Shimmer 0 | bars | 200 | 18 | 1 code |
  | source, 3 m tube, 0.5 mm holes, Black, +1 stop, Shimmer 0 | scene | 260 | 0 | 0 |
  | Over, shape on transparency, Field 0.8 m, Tube Height 0.3, Shimmer 0 | alpha | 180 | 1,610 | 1 code |
  | source, silence, Shimmer 0 | scene | 120 | 5 | 1 code |
  | source, the defaults, Shimmer 0.5 (reported, not judged) | scene | 330 | 66,463 | 195 codes |
  | source, None (host FFT), Shimmer 0 (reported, not judged) | scene | 120 | 99,761 | 201 codes |

  Alpha identical but for one code on the alpha clip. The negative control (rutest with Gas one
  slider step, 0.001, off on the first case) puts 33,363 values off, up to 199 codes. So on the
  feed path the wasm duct lands on the Mac's to within the GPU's last code, and the page's
  flames on the first case (13.45-28.11 cm) are rutest's (13.5-28.1). The two unjudged cases differ for the clock reason above.
- **Also checked on the page** (CDP, the real GPU): the defaults read back as the plugin's
  (L+R, Linear Mag, 145.0 dB, 1.524 m, 2.20 cm, 0.92 mm, 3.00 Pa, 20.0 cm, 0.50, 6.0 m, 1.90 m,
  20% up, 0.00 stops, Grid; the Over has Mix 100% in place of Backdrop); the flames move with
  the track (the tallest swinging between about 19 and 64 cm a few times a second at the defaults), the
  lamp is green on the feed, steady red on zeros, amber on the host FFT; Flame changes the
  picture paused, Gas changes it playing (the negative control above; paused it cannot, since
  the flames follow the samples fed); a WAV chosen through the file input decodes and drives
  the flames; all nine presets render on both plugins with no GL error, and a Restart after
  "No shimmer" gives the same first frame before and after another preset; the Plugin menu
  starts a new instance from time 0 at that plugin's defaults; Copy link carries
  `plugin=over`; all four stages the compiled plugin handed to glShaderSource were the page's
  (none refused); no horizontal scroll at 390 px; no console errors.
- **Every gap, as the page discloses it** (banner, the panel's note, the host row's tooltips,
  the "does not reproduce" list): it runs the plugin, not a port, and the units, tooltips and
  presets are the page's; no audio device or microphone, earshot built without capture, Audio
  Input, Rescan Inputs and the Audio buffer off the panel, the live-device path absent; the
  audio is the harness's track or a file decoded, resampled to 48 kHz and looped in the page,
  never played aloud; Channel acts only on a stereo file, FFT Law only on the host FFT; "None
  (host FFT)" runs on a synthetic spectrum, not a real FFT, and is uncalibrated; every change of
  audio or plugin is a new instance from time 0, and the page's default audio is not the
  plugin's; the defaults flare rather than dip; GL is emscripten's WebGL2 with five shimmed
  entry points (and three no-op timestamp stubs) and the kit's GLSL port; the clock is the page's and primed, the shimmer carries
  the prime, and a paused control move feeds nothing; a frame is a display refresh (the feed
  path does not depend on it, the fallback does); WebAssembly has no fused multiply-add and
  musl's libm; the Over's clip is the kit's, premultiplied, its whole texture; the warning is
  the page's; the About block is off the panel; nothing is measured, and the plugin has never
  been in Resolume or opened a device.
- **Traps hit**: the FFGL SDK's FFGLFBO allocates the R32F plume with a `GL_RGBA` client format
  and no data, which desktop GL takes and WebGL2 refuses (OpenGL ES 3.0 pairs R32F only with
  `GL_RED`/`GL_FLOAT`), so the shim's glTexImage2D gives R32F `GL_RED` when there is no
  data, passes the hole table's RGBA32F upload through, and aborts on anything else;
  `needFloat` makes the kit enable EXT_color_buffer_float or refuse to start, since R32F is a
  render target. Rubens.cpp sets its geometry uniforms in a helper that takes the shader as a
  parameter, so the uniform check expands that helper into each caller. A paused Gas move
  changes nothing on screen (the jets act on samples as they are fed), which looks like a dead
  control and is not: Flame, which sets the quiet height directly, does change a paused frame.
  The kit's Composition select is blank with `?size=` (not one of its presets), which is the
  kit's, not a fault.

## Arena-native presets (v0.1.3)

Eight presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`). SW Rubens (Sources): Textbook
Dips (the defaults at Gas 100 Pa), Stiff Jets on Black (the same, Black, Shimmer 0.3), Long Tube
(3 m, 1.88 cm pitch, so 160 holes, Gas 30 Pa, Flame 12 cm), Schlieren Dots (Gas 100 Pa, Dots,
Distance 15 m, Shimmer 1), Small Holes Low Flames (0.5 mm holes, Gas 100 Pa, Flame 5 cm, Black,
Exposure +0.5). SW Rubens Over (Video Effects): Heat Haze (Gas 100 Pa, Distance 20 m, Shimmer
0.8), Long Tube Curtain (3 m, 1.88 cm, Gas 30 Pa, Flame 12 cm, Distance 10 m), Gentle Glow (Gas
100 Pa, Flame 5 cm, Shimmer 0.2, Distance 3 m, Exposure −1). Each sets Length, Hole Pitch, Hole
Size, Gas, Flame, Shimmer, Distance, Exposure and (source) Backdrop. One ledger keyed `RU01`
for both plugins.

- **Flashing decided the set.** The defaults are over photosensitivity guidance with loud
  music: by the fleet's flash rule (marbling's flashcheck.py, on `rutest --film` at 384x216,
  60 fps, 450 frames) the source measures 2.5 flashes/s per third-of-frame window and 1/s
  full-field on the harness's track, 4.5/s and 3/s on a louder copy (~−6 dBFS RMS); the Over
  2.5/1 and 4.5/2. Every preset raises Gas to 30 or 100 Pa (the guide's documented fix) and
  measures at most 0.5/s per window (Stiff Jets on Black, loud) and 0 full-field, at the
  default Volume (145 dB; Volume is in `keep`, so a user's Volume carries over and can undo
  this). The fleet's bound for bundled presets is 2/s per area and 0.5 Hz full-field, and no
  riskier than the defaults. The pilot lamp blinks at 2 Hz in a few pixels, only while a
  device is opening or missing; none of the presets touches the input. Re-measure any new
  preset the same way before shipping it.
- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(rubens_core … RU01)`) compiles that in, so commit both: the build
  needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's `build . --check`
  and fails if the XML is stale; it is skipped loudly when the kit is missing
  (`ARENA_PRESETS_KIT` overrides the path).
- **Values are the host's 0..1**, as `--set` takes them (Gas 0.66667 is 100 Pa, 0.49237 is
  30 Pa; convert through `Controls.cpp`'s maps); choices (Backdrop) by option NAME, looked up
  in `presets/arena-schema.json`, never by position.
- **`keep` (no preset touches them):** Audio Input, Channel, FFT Law, Audio (Resolume's FFT
  buffer and its Composition/Local/External choice), Volume, Field Width, Tube Height, and on
  the Over Mix and Arena's own Opacity. Rescan Inputs is an event and the About block is text
  and buttons: never carried.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control
  list into `presets/arena-schema.json` (redo it when a control changes); `check` and `shots`
  need Arena restarted on the new build, because it reads the preset folder once, at startup.
  The Mac rig is silent: `shots` stills cannot show anything the music does.
- **The install:** the constructor calls `installBundled` once per process, only inside Arena
  or Avenue (compiled out of the wasm). It replaces only a preset it wrote and the user hasn't
  edited, and never deletes one, so a renamed or dropped preset stays on users' disks: keep the
  names stable. `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build` refuses
  one.
- In Arena 7.29 on macOS all eight were listed, recalled exactly and drawn as stills on a
  test picture, never watched moving.
