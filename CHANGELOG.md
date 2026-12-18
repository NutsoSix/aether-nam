# Aether NAM changelog

## 0.9.0 — COBALT 120 mastering EQ, MASTER METER pop-out

- **COBALT 120** (`cq_*`, header switch **EQ**): a dual-channel, five-band mastering
  equalizer in the style of the high-voltage-rail German mastering parametrics.
  Bands: LF 10-330 Hz, LMF 33 Hz-1 kHz, MF 128 Hz-4.1 kHz, HMF 310 Hz-10 kHz,
  HF 760 Hz-24 kHz. Gain is +-20 dB per band, and the **1/4** switch narrows it to
  +-5 dB for fine moves.
- Each band can be **Constant Q** (Q 0.6-15; the width stays put whatever the gain)
  or **Proportional Q** (Q 0.08-5.8). In Proportional Q the gain range follows the
  width: +-20 dB at the narrowest, +-2.8 dB at the broadest.
- **Channels**: Stereo (linked), Dual L/R or Mid/Side, with COPY 1 > 2 / 2 > 1.
  **41 Detents** click gain, frequency and Q into the hardware's 41 steps.
- **Auto Bypass** switches between the EQ and the dry signal every *Interval*.
  **Level match** brings the dry signal to the EQ's K-weighted loudness, so louder
  never fools you.
- **Analog**: the unit's own 10 Hz low end, a little component tolerance between the
  channels, and 120 V-rail headroom (clean to about +8.5 dBFS, then a soft limit).
- **Analog-matched bells, zero latency**: every band follows its analog curve within
  0.15 dB up to Nyquist (a standard bilinear bell is up to 2.5 dB off up there). There
  is no high-frequency cramping, even at 44.1 kHz.
- **Response view**: the exact curve of each channel. Drag a node to set frequency and
  gain, Shift for fine moves, mouse wheel for Q, double-click for 0 dB. There is an
  optional output spectrum and a +-12 / +-24 dB scale. Position: Post before the comps,
  Post after them, or Pre into the amp.
- **MASTER METER pop-out**: **POP OUT** puts the meter in its own window, which stays on
  top so you can watch it while you work on the console, EQ or comps. **DOCK** (or
  closing the window) puts it back. While it is out, the METER button brings it to the
  front, and it reopens with the plugin window.

## 0.8.0 — MASTER METER, AURUM 67 vari-mu limiter

- **MASTER METER** (header switch **METER**): a loudness and peak meter for mastering
  that follows the standards. It uses ITU-R BS.1770-4 K-weighting at any sample rate
  and measures Momentary (400 ms), Short-term (3 s) and gated Integrated loudness
  (EBU R128 / Tech 3341), plus Loudness Range (Tech 3342), PLR, PSR and max values.
  True peak is 4x oversampled (2x at 88.2/96 kHz), with a hold per channel. The
  bars also show sample peak and 300 ms RMS. A bottom strip has phase correlation,
  balance and M/S width.
- **Fine trace**: 10 ms resolution with 10 s / 30 s / 1 min / 5 min / 15 min windows.
  It shows the momentary band, the short-term line, the running integrated value and
  a +-1 LU target band. A true-peak lane shows the ceiling and the overs. *Show
  input* overlays the input's short-term loudness, and IN > OUT shows the gain of
  the chain. The history keeps running while the editor is closed.
- **Delivery targets**: Streaming -14 / -1 dBTP, Apple Music -16, EBU R128 -23,
  ATSC A/85 -24 / -2, Podcast -16, Club/CD -9 / -0.3, Film -27 / -2. Readouts can
  be in LUFS or in LU relative to the target. Overs are counted against the ceiling.
  **Reset on play** and **Only while playing** follow the host transport. The meter
  settings are saved with the session.
- Verified against the EBU Tech 3341 test signals (cases 1-4: -23.0 +-0.03 LU) and
  the Tech 3342 signals (LRA 5 / 10 / 20 LU) at 44.1, 48 and 96 kHz, plus true peak.
- **AURUM 67** (`au_*`, Comps sub-tab 6): a twin vari-mu tube limiter in the style
  of the 670. The gain cell is the solved feedback loop of a remote-cutoff tube: it
  starts softly, and the ratio keeps rising with level. **Bias** runs from soft to
  firm. It has the six classic **Time Constants**, including the program-dependent
  positions 5 (2 s / 10 s) and 6 (0.3 s / 10 s / 25 s). **AGC** is Left/Right (with
  Link) or Lat/Vert (sum/difference). **Tube** colour grows with gain reduction, and
  **Iron** saturates the lows in the transformers. There are also Input drive,
  Threshold, Output, Mix and a sidechain HPF. Twin backlit VU meters with true VU
  ballistics show GR or output VU, next to a fine GR trace (one point per 64
  samples) and the live transfer curve. Zero latency, Pre or Post, placed after
  ONYX and before ARGENT DS.
- The flow strip fits 14+ stages without cutting off their names.
## 0.7.1 — NAM Manager memory, GNARLY, ANALOGX HOST

- **NAM Manager remembers its library.** The scan is saved to
  `%APPDATA%\Aether NAM Tape\NAM Manager Library.json` and shown at once next time,
  with no rescan. Add folder scans only the new folder, Remove folder forgets its
  files without scanning, Organize keeps the list in step. Rescan is only needed when
  you add, move or delete model files yourself.
- **GNARLY** (`gn_*`): the Gnarly3 drive (-24..+24 dB) into a resonant 12 dB/oct
  low-pass (Q 0.7..50), as a Comps sub-tab with a live response curve. Position
  **Post** (master bus, before the compressors) or **Pre** (last stage before the
  amp), plus Mix and Output. Zero latency; off by default.
- **ANALOGX HOST** (`ax_*`): hosts a VST3 plugin inside Aether, made for **AnalogX
  Genesis** so its `.gen` profiles play in Aether's chain (Genesis plays them; Aether
  does not read `.gen` files). One click loads Genesis and opens its window; the
  plugin and its settings are saved with the session. Position Post / Pre, Mix (dry
  lined up with the plugin's latency) and Output.
  - **Own CPU core** (default on): the hosted plugin runs on its own real-time thread,
    in parallel with Aether's NAM models. Adds a fixed 2 x frame of latency (frame
    64 / 128 / 256 / 512 samples, default 128 = 5.3 ms at 48 kHz), reported to the
    DAW. Late frames are counted in the panel.
  - Genesis' own GPU mode needs the GPU Audio SDK; Aether cannot change that. Own CPU
    core is the speed-up Aether can give it.

## 0.7.0 — gain staging, NAM Manager, ONYX and ARGENT DS, VolfSabre merge

- **True Input** (`trueInput`): level of the whole input, dry path included, first in
  the chain. Auto-gain never undoes it.
- **Preamp gain** (`preampDb`) is now separate from the **NAM drive** (`inputDb`, same
  ID as the old Drive, now after the preamp). Old sessions with a preamp have their
  Drive value moved to Preamp gain, so they sound the same.
- **Band drive** (`bandDrive1..3`): a Drive knob on each band's NAM input. Auto-gain
  cancels preamp gain, NAM drive and every band drive.
- **NAM Manager**: library folders, automatic left / right / stereo-pair / mono sorting
  from file names and Left/Right folders, capture levels from -6 / 0dB / +6 marks,
  Load to band (L to channel 1, R to channel 2), Organize files with Undo, smart
  partner loading with Link L+R, drag-and-drop onto capture slots.
- **ONYX** (`ox_*`): stereo bus compressor in the style of the Dramastic Obsidian.
  Zero latency.
- **ARGENT DS** (`ag_*`): mastering compressor / limiter / de-esser in the style of the
  Weiss DS1, look-ahead 0-5 ms (reported as latency), Average release.
- The Volfsabre tab is now **Comps** (VOLFSABRE / ONYX / ARGENT DS).
- **Volfsabre gets the standalone VolfSabre's features**: Steroids ratio, stereo link
  (`vs_link`), drive (`vs_drive`), H2 / H3 trims (`vs_h2`, `vs_h3`) and seven DAC
  reconstruction filters (`vs_dac`, +31 samples latency when on). Defaults keep the
  old sound and latency.

## 0.6.1 — GPU GRU, knob-conditioned models, faster GPU RNNs

- **GRU models on the GPU.** AIDA-X / RTNeural and GuitarML GRU models (both gate
  styles: PyTorch / Keras reset_after, and Keras reset_after=False), stacked RNNs
  (up to 4 layers) and LSTM JSON with a tanh head now run on the GPU through a
  generated recurrent kernel. Each gate row's sums are split over up to 8 GPU
  threads and the weights are cached in on-chip memory when they fit. Every
  model is checked against Aether's CPU RNN engine before it plays. On a 512 MB
  integrated Radeon: GRU-12 to GRU-40 about 1 ms per 512-sample block, GRU-64
  2.6 ms (budget 4 ms at 48 kHz), max difference to the CPU below 1e-6.
- **Knob-conditioned models** (GuitarML / Proteus-style `"input_size": 2`, captured
  at several settings of a gain, drive or EQ knob) now load. The new **Model knob**
  (Routing card, lit while such a model is loaded; host parameter "Model Knob")
  picks the setting; it glides over about 20 ms so it never clicks. CPU and GPU.
- **Faster GPU for JSON LSTMs.** AIDA-X / GuitarML LSTM JSON now also uses the new
  kernel. Real 40-unit models (AnalogX Genesis profiles) take about 2 ms per block
  on the 512 MB iGPU, where the 0.6.0 GPU LSTM engine needed 8 ms and fell back to
  the CPU. The 0.6.0 engine stays as the fallback.
- The status line names the kind: "GPU active (AIDA-X / RTNeural GRU): ...",
  with "(Model Knob)" for a conditioned model.

## 0.6.0 — GPU WaveNet, small GPUs, JSON models, Eco CPU

- **GPU WaveNet.** WaveNet models (A1 standard / lite / feather / nano, most
  custom WaveNets) now run on the GPU. Aether writes and compiles a compute
  kernel for each model when it loads, and checks its output against the NAM
  core before it plays. 512 MB integrated Radeon (Ryzen 5 4500U): A1 standard
  1.0 ms per 512-sample block, max difference to the CPU 5e-6.
- **Small GPUs.** The GPU needs 256 MB (was 2 GB): 400 / 512 MB cards and
  integrated Radeon / Intel GPUs qualify. The discrete card is tried first.
  GPU LSTM also runs on these cards now (1.2 ms per block on the same iGPU).
- **JSON models.** The file dialog takes `.json`: NAM-format JSON, AIDA-X /
  RTNeural (Keras) and GuitarML (PyTorch) LSTM and GRU models, skip connection
  included. LSTM JSON models can run on the GPU.
- **Eco CPU** toggle: NAM's fast tanh / sigmoid. WaveNet A1 standard 19.6% to
  5.1% of one core; difference -61 dB. Models without tanh are unchanged.
- Switching GPU or Eco CPU rebuilds the loaded models (before, you had to load
  them again). A GPU that stops responding while playing now hands every model
  to the CPU and says so (before, the slot went silent).
- Fixed: the GPU LSTM fallback path for drivers that refuse shared GPU memory
  copied its buffers the wrong way round and could never work.
- Model files with non-ASCII characters in the path load correctly.
- Default off: old sessions sound the same.

## 0.5.1 — multi-core NAM

- New **Multi-core** toggle (Routing & Oversampling card): the NAM models of
  each channel and band run on several CPU cores at once. Same output, sample
  for sample. Stereo, 3 bands, 2x oversampling with WaveNet A1 models: 12.2 ms
  to 3.8 ms per 256-sample buffer on a 6-core PC.
- All instances share one worker pool. A busy pool makes the other instances
  run single-threaded for that buffer, so many instances (or StemDrive Console
  copies) never overload the CPU.
- Off while GPU mode is active. Default off: old sessions are unchanged.

## 0.5.0 — full S-50 / ASR-10 faceplate pages, S-50 punch and deep lows

- Header view switch CONSOLE / S-50 / ASR-10. The S-50 and ASR-10 views are
  the complete standalone hardware plates; every control is an Aether
  parameter. A plate's BYPASS takes that machine in or out of the sampler chain.
- ASR-10: DAC model, interpolation, clock engine, resolution, custom clock,
  1-4 resample passes, Treble Air, HF Width, HPF / LPF, input / mix / output.
- S-50 (DSP = standalone S-50 1.2.0): new Punch control, new Deep 6-Point
  interpolation (default), deeper Low End (+5 dB at 50 Hz at full), full
  80 Hz phase rotation (the old blend notched the kick), Full Range clock,
  Pitch Grit now +/-12 st.
- Sampler Drive pushes both machines at roughly the same level.
- Sessions with the S-50 on load the new S-50 defaults and sound fuller.

## 0.4.1 — refreshed S-50 / ASR-10 sampler engines (effects)

- The Sampler page runs the current S-50 Super Engine 1.1.0 and ASR-10 Super
  Engine 0.4.0 DSP, the same code as the standalone plugins.
- New controls: **S-50 Rate** (15 / 30 kHz), **S-50 Softness** (8-stage
  envelope), **S-50 Pitch Grit** (pitched-down-sample grit without changing
  pitch), **ASR Filter Snap** (dual series filters) and **ASR ESP Depth**
  (ESP glue, ensemble width, early reflections).
- `S-50 > ASR-10` follows the chain recipe: hot S-50 input through Mix Out,
  then the ASR-10 at 29.76 kHz with filters and ESP.
- Everything stays an audio effect: no MIDI, no pitch change, no added latency.
- Sessions from 0.4.0 load with the new controls at their defaults; with the
  sampler on they will sound a little different (updated engines).

## 0.4.0 — 13 studio preamps, preamp skins, ASIO standalone

**Input preamps.** The drive stage is now a selectable studio preamp: 13
console and mic preamp types for vocals, drums, bass and instruments (not guitar
amps): CLEAN 101, BRIT 73, PUNCH 312, CONSOLE 4K, TUBE 610, VALVE 737,
BROADCAST 76, ABBEY TG, ISLAND 69, RED 110, A-RANGE, GERMANIUM, VOX TUBE.
Each has its own transformer and EQ voicing and saturation curve (valve,
transformer, op-amp or VCA), with anti-aliased drive. Small-signal gain stays at
unity, so the preamp shapes tone and only adds harmonics when you raise **Pre
gain**. Switching is a click-free 20 ms crossfade. "Aether (no preamp)" is the
default, so older sessions sound unchanged. See PREAMPS.md for each preamp's
sound and best uses.

**Preamp skins.** The faceplate, panels, knobs and tabs take the selected
preamp's colours (BRIT 73 blue-grey with red knobs, PUNCH 312 black and blue,
TUBE 610 brown and amber, RED 110 crimson...). Volfsabre stays gold.

**Input channels.** New Routing → Input selector: Stereo / Mono: in 1 /
Mono: in 2. A mic or DI on one interface input now feeds both sides.

**Standalone and ASIO.**
- On first launch it opens your hardware ASIO interface (inputs 1-2,
  outputs 1-2). Virtual and generic drivers (ASIO4ALL, FlexASIO, ASIO Link,
  DAW drivers) are skipped; if no hardware driver opens, it uses Windows Audio.
- The input is live by default (it used to start muted).
- If the device cannot open (driver busy in a DAW, interface unplugged), the
  app says so and opens Audio/MIDI Settings.

**Icon.** New gold icon, built into the exe, window and taskbar (no
post-build patching). The installer uses it too.

**Installer.** Shows and lets you change both install locations: the
standalone/docs folder and the VST3 folder. The finish page shows where
everything went.

## 0.3.0 — Volfsabre + sonic and visual overhaul

**Volfsabre** (from the VolfX project) is now part of Aether NAM: an FET
mastering compressor with its own pop-out window (gold faceplate, GR VU,
1176-style ratio buttons, LUFS readout). Header button **VOLFSABRE** opens it;
it stays a single plugin, its `vs_*` parameters are automatable and saved with
the session, and the window remembers whether it was open.

- **Position:** Post (master bus, last stage) or Pre (compress into the amp).
- Input / Output, Attack 20 us-200 ms, Release 20 ms-2.5 s (program-dependent
  second stage), Ratio 4/8/12/20/All, Nuke, SC HPF, Mix (parallel), Delta,
  IC Balanced / UTM Transformer input, FET Comp / Amp A / Amp B, Stereo /
  Dual Mono / M-S, 1x/2x/4x oversampling (constant latency).
- Fixed from VolfX (which did not compile as shipped): detector coefficients
  made Attack and Release do nothing (0.65 ms / 1.7 ms whatever the knobs
  said); the Delta dry delay depended on the host block size (+3 to +4.5 dB
  instead of a null); UTM was +4.9 dB louder than IC; the input smoother
  advanced twice per sample.

**Sound fixes in Aether NAM**

- NAM oversampler ran truncated kernels (63/127/255 taps of 65/129/257-tap
  designs): now symmetric, exactly 32 samples latency, flat to 20 kHz.
- Dry path is delayed by the wet latency (oversampling, tape, GPU): Mix and
  Delta now null (-87 to -92 dB) instead of comb-filtering.
- Reported latency with tape on is correct from the first block.
- Tape: wow drift no longer steps (clicked every ~8 s); richer wow/flutter
  (two capstan tones + band-limited jitter); hiss is pink-shaped and the Hiss
  knob is the true RMS level; whole-sample tape delays for exact alignment.
- Block-rate steps removed from calibration morph, IR mix and IR presence.

**New UI:** signal-flow strip (click a stage to open it), one page per stage,
embedded fonts, scalable layout, gold logo and Volfsabre styling.

**Tests:** `-DAETHERNAM_BUILD_TESTS=ON` builds `AetherNamTests.exe` (latency,
null, ballistics, level, THD, stability, hiss level; `--snapshot <dir>`
renders the UI to PNG). pluginval strictness 5 passes.

**Tape version (built on 0.2.0):** merges a `.nam` Neural Amp Modeler profile with real tape-machine controls (ips speed, NAB/IEC pre/de-emphasis around the model, bias, wow/flutter, wear, azimuth, crosstalk, hiss, 3-way Clean/Nominal/Hot calibration). The NAM sits inside the tape chain (pre-emphasis -> NAM -> de-emphasis/head bump) so the model behaves like the magnetic medium.
