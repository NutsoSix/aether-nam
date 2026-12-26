# Aether NAM Tape

A Windows audio effect (VST3, CLAP and a standalone app with ASIO) that runs
[Neural Amp Modeler](https://github.com/sdatkinson/NeuralAmpModelerCore) captures
inside a full analog-style chain: studio preamps, tape machine, cabinet IR,
S-50 / ASR-10 sampler colour, converter models, ten compressors (Volfsabre FET,
ONYX bus, AURUM 67 vari-mu, TUNGSTEN tube, ARGENT DS mastering and the RACK: FET,
opto, diode bridge, PWM and VCA), the GNARLY resonant filter, a VST3 host slot,
six state-space mastering EQs, a master-grade loudness meter, a Session Console
(A-D rig snapshots, loudness-matched compare, whole-chain delta), DRIVE MORPH and
GENRE ASSIST, FMX STEMDRIVE (a stem-splitting console with Flow `.fmx` Spaces as a stage)
and MICVAULT (64 studio and 64 stage microphones as a stage).
Made for vocals, drums, bass, guitars, buses and whole mixes.

![Aether NAM](docs/screenshot.png)

## Download

Get **AetherNam-0.22.1-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/aether-nam/releases/latest).
It installs the VST3 (folder of your choice), Aether NAM MO (the multi-out
instrument version), Aether NAM Return (a stem through its own full chain) and
the standalone app. A portable
zip and the full source are on the same page.

Requirements: Windows 10/11 x64, a CPU with AVX2.

## The sound

Real amp, preamp and tape captures inside a warm, analog-style chain. Go from clean
and silky to thick, gritty or crushed. Add tape wobble, 12-bit sampler crunch,
compression that glues or punches, and reverb that drifts like a slowed record but
stays in time.

## Features

**Neural captures**

- Loads `.nam` models, AIDA-X and GuitarML `.json` models (knob-conditioned ones too)
  and `.wav` linear models.
- Morph between up to three captures, or split the sound into up to 3 bands.
- 2x, 4x or 8x oversampling for cleaner saturation.
- Can run models on the graphics card or on several CPU cores. Eco CPU lowers the load.
- NAM Manager sorts your models and pairs left and right files.

**Tone**

- 13 preamps, from transparent to silky tube to dirty germanium, each with its own
  faceplate.
- Tape machine with speed, NAB/IEC EQ, bias, wow, flutter, wear, azimuth and hiss.
- Zero-latency cabinet impulse responses, or a hi-fi speaker system in a room.
- S-50 and ASR-10 sampler colour with full faceplate views, and pitch control on the
  ASR-10.
- MICVAULT: 128 microphone voicings, 64 studio and 64 stage.

**Dynamics and EQ**

- 10 compressors: FET, opto, tube, vari-mu, diode bridge, PWM, VCA, bus and mastering.
- TRANSIENT 99 for more punch or longer tails.
- GNARLY drive with a resonant filter.
- 6 mastering EQs.

**Space**

- REVERB: small to big rooms, or SLOWED for the slowed + reverb sound, pitched down but
  still in time.

**Stems**

- Splits a song into 14 parts, each with its own drive, gain and insert.
- Send any stem to its own DAW track with StemDrive Return (see below).

**Mixing tools**

- A-D snapshots, with MATCH to compare them at the same loudness.
- DRIVE MORPH moves the whole chain from open to molten with one knob.
- GENRE ASSIST listens to the song, sets a starting point and lists every knob it moved.
- MASTER METER for loudness and true peak.

**Aether NAM MO:** the same plugin as a multi-out instrument. It hosts another VST3
instrument and plays it through the NAM and the whole chain, runs up to 32 VST3 effects
in chains or racks, and sends stems out on Ch 1-16.

![S-50 page](docs/s50_page.png)

## Quick start

1. Put it on a track and load a `.nam` model.
2. For preamp, tape or compressor captures, switch **Outboard** on.
3. Pick a preamp, then set **Preamp gain** and **NAM drive**.
4. Add only the stages you need, then compare setups with **A-D** and **MATCH**.

NAM models and impulse responses are not included. The gear-style sounds are voicings in
the style of classic equipment, not made or endorsed by the original makers.

## Stems on their own DAW tracks, with StemDrive Return

Aether NAM Tape has a stem console built in (the **STEMS** view). With **StemDrive
Return**, each stem plays on its own audio track. Return is a separate small plugin: it
comes with the [NutsoSix Master Suite](https://github.com/NutsoSix/master-suite/releases/latest)
and with [StemDrive Console](https://github.com/NutsoSix/stemdrive-console/releases/latest).

1. Put Aether NAM Tape on the song's track. In the **STEMS** view, switch it on and
   leave **Mix** at 100%.
2. Choose the **Position**. **Post** gives stems that already have the NAM, tape and
   cab sound. **Pre** gives stems from before the NAM.
3. Click **OPEN CONSOLE** and load **StemDrive Split**. Leave **SEND** on Bus 1.
4. Make one audio track per stem, put StemDrive Return on each and pick the stem.
5. Ableton Live: set *Audio From* to the Aether track and *Monitor* to **In**.

**The sound:** in Post, the whole song hits the amp, tape and cab together, so the
parts share one tone. Then you split it and give each stem its own drive, level and
effects. In Pre, you get the stems from before the NAM, with only the console's drive
on them, ready for a different treatment on every track.

A stem that plays on a Return leaves Aether's own output, so you don't hear it twice.
Set the channel's **Out** to **Return + Master** to keep it in both. Stages after the
console, such as the limiter, don't reach the Returns.

In Post, a Return doesn't count the delay of the stages before the console. If the
stems sound late, switch off NAM oversampling and GPU, or correct it with the track's
delay setting.

Aether NAM MO doesn't use Return: its stems come out on Ch 1-16.

## New in 0.22.1: the stems console is a real desk

![The stems console](docs/stems_console.png)

The FMX STEMDRIVE console (STEMS, Open Console) in Aether NAM Tape, MO and Return
has the same look as FMX StemDrive 0.3.0: painted steel channel modules between
walnut cheeks, knurled knobs with coloured caps, stem names on scribble tape, lit
buttons, LED ladders, long-throw faders with a dB scale and a leather arm rest.

- **New:** a VU meter on the console's master (0 VU = a peak of -8 dBFS).
- **New:** on a high-density screen (150 % scaling and more) the desk scales to the
  window, so a whole strip fits, from Gain to Mute.
- The sound, the parameters and saved sessions are unchanged.

## New in 0.22.0: Aether NAM Return, NAM and every effect on each stem

![Aether NAM Return](docs/return_view.png)

**Aether NAM Return** is a new VST3 effect: StemDrive Return and the full Aether
NAM in one plugin. Pick a stem in the bar at the top, and that stem goes through
its own preamp, NAM models, tape, cab, EQs, compressors, mics and reverb.

1. Put a console on the song: StemDrive Console, FMX StemDrive, or Aether NAM
   Tape with its STEMS stage on. Send Bus: Bus 1.
2. Add an audio track per stem and put Aether NAM Return on each. A fresh one
   picks the next free stem by itself.
3. Shape every stem on its own. The console's channel leaves its master while a
   Return plays it (Out: Auto).

- For guaranteed zero latency in Ableton Live, set the track's Audio From to the
  console's track and Monitor to In.
- Bus, stem, level and latency are saved with the song. Snapshots A-D and a
  sound saved in Aether NAM Tape change the chain, not the chosen stem.
- Each instance is a full Aether NAM, so NAM models on many stems need CPU.
  Eco CPU, GPU or freezing a track help.
- The MO builds have no send bus: use Aether NAM Tape, not MO, as the console.

Aether NAM Tape and Aether NAM MO sound the same as 0.21.0.

## New in 0.21.0: REVERB, slowed reverb and room reverb

**REVERB** (new view), in Aether NAM Tape and Aether NAM MO:

- **SLOWED:** the "slowed + reverb" sound, in time with the song. The whole sound is
  pitched down like a slowed record, the tempo stays, and a long, drifting tail is added.
  **SLOW** goes from 0 to -12 semitones (-3 sounds like 84% speed). **WOBBLE** adds the
  slow speed drift of a worn tape.
- **ROOM:** early reflections and a short tail. No pitch change, no added latency.
- **SIZE, DECAY** (0.1 to 15 s), **PRE-DELAY, TONE** (how dark the tail is), **LOW CUT**
  (reverb only), **WIDTH, MIX, OUTPUT.** Mix at 0% in SLOWED leaves the slowed sound
  without reverb.
- **Position:** Post (the finished mix, before the ARGENT limiter) or Pre (into the amp).
- **SLOWED + REVERB, DEEP SLOWED, UNDERWATER, SMALL ROOM, STUDIO ROOM, BIG ROOM:**
  starting points that switch it on.
- SLOWED adds 13 ms of latency, reported to the DAW. Off by default, so older sessions
  sound as before.
- To keep the tempo, SLOWED leaves out short pieces of the sound between the hits. It
  does not make the song longer.

![The REVERB view](docs/reverb_view.png)

## New in 0.20.0: the hosted instrument goes through the NAM and everything (Aether NAM MO)

**Comps > PLUGINS > INSTRUMENT > Through NAM + everything** (on by default), in Aether NAM MO:

- While an instrument plays, STEMDRIVE runs as the last stage. The instrument passes the
  EQs, compressors, preamp, NAM, tape, cab, bus stages and limiter first, and
  **Ch 1-16** carry that finished sound. Before, in the Pre position, the Ch outputs left
  ahead of the NAM.
- This also moves the console for a song on Audio In, for as long as the instrument is on.
- Switched off, STEMDRIVE runs where its **Position** says, as in 0.19.1.
- Console channels are set to **Direct** by default: they play on their Ch output only.
  **Both** or **Master** sends them to **Output** too.

Aether NAM Tape (the effect) sounds as in 0.19.1.

## New in 0.19.1: the hosted instrument goes through the stems (Aether NAM MO)

With nothing routed to **Audio In**, the usual case on an instrument track, the STEMDRIVE
console silenced the sound of the **INSTRUMENT** slot, and in the Post position the whole
chain. Now:

- The hosted instrument goes through STEMDRIVE (separators, channels, inserts) and out on
  **Ch 1-16**, with Audio In on or off, in the Pre and the Post position.
- The INSTRUMENT page says whether STEMDRIVE is on. It is off by default: switch it on in
  the STEMS view.
- The console's **AUDIO IN** readout shows the instrument's level while it plays.

Aether NAM Tape (the effect) sounds as in 0.19.0.

## New in 0.19.0: TRANSIENT 99, a transient shaper before the compressors, and ASR-10 PITCH

**Comps > TRANSIENT** (new tab), in Aether NAM Tape and Aether NAM MO:

- **ATTACK** makes the start of every hit louder (up to +20 dB) or softer (down to
  -12 dB). **SUSTAIN** makes the tails longer or shorter. There is no threshold: quiet
  and loud hits are shaped alike.
- **SPEED**, 2 to 60 ms: how much of the start ATTACK works on, from the click to the
  whole punch.
- **LINK** (same gain on both channels), **OUTPUT**, **MIX**, and **Position**: Post (master
  bus) or Pre (into the amp), always before the compressors.
- The display shows the sound before and after, and the gain that shapes it.
- **SNAPPY DRUMS, KICK PUNCH, BIG ROOM, BUS GLUE, TAME:** starting points that switch
  it on.
- No added latency. Off by default, so older sessions sound as before.
- SUSTAIN sounds exactly as in the Transient99 plugin. It also moves the overall
  level, most in the bass; OUTPUT evens it out. ATTACK and SPEED are new: in
  Transient99 0.1.0 they had no effect.

### ASR-10 PITCH

**PITCH** on the ASR-10 faceplate (and "ASR pitch" on the Sampler page), -24 to +24
semitones, before the ASR-10's converter:

- **SHIFT:** the pitch really moves and the tempo stays. Every hit restarts on time, within
  about 2 to 6 ms, the most at a full octave.
- **TONE:** the tune stays; only the grain and top end of the pitched sample come through.
- **Down:** dense and grainy. The lower the key, the more of the stored sound's images come
  through, with a little more low end and width.
- **Up:** smooth. The sound is band-limited before it is stored, so almost nothing folds back,
  with a light lift on top.
- Turn the ASR-10's **MIX** down for the original with the pitched sound under it.
- No latency is reported to the DAW. At 0 st nothing changes, so older sessions sound as before.
- A voicing in the style of the ASR-10, not a measurement of a real unit.

## New in 0.18.0: MICVAULT, 128 microphones in the chain

**MIC** (new view, top right), in Aether NAM Tape and Aether NAM MO:

- **The whole MicVault 2.1 locker:** 64 studio and 64 stage microphones and
  Reference Direct, with the same sound as the MicVault plugin.
- **Position:** Pre, into the EQs, comps and the amp (after the STEMDRIVE console),
  or Post, right after the amp, tape and cab.
- **Pattern**, **Axis**, **Distance**, **Proximity**, **Pad**, **Low cut**, **Color** (the mic's
  tube or transformer), **Phase**, **Output**, **Mix** and **off-axis correction**. **NATIVE**
  sets the mic's own pattern.
- **VOCALS, DRUMS, VOICE-OVER, GUITAR, STAGE:** starting points that switch the mic on.
- No added latency. Off by default, so older sessions sound as before. SESSION
  snapshots keep their own microphone.
- The mics are voicings in the style of classic studio and stage microphones, not
  measurements of single units.

![The MIC view](docs/mic_view.png)

## New in 0.17.0: EFFECT CHAIN in Aether NAM MO

**Comps > PLUGINS > EFFECT CHAIN** (Aether NAM MO only):

- **Up to 32 VST3 effects**, from top to bottom. Each can be switched off, moved,
  opened or removed.
- **Racks:** chains side by side, each with its own volume, pan and on / off.
  **+ Left / Right** makes a pair: one chain for the left output, one for the right.
  Chains with different latencies are lined up. Pan works as in Live: 0 dB in the
  centre, +3 dB at the ends.
- **Drop a Live rack (.adg)** and its VST3 effects load with their settings, order,
  on / off, parallel chains, chain volume and pan. Live's own devices and Max
  devices run only inside Live; they are left out and named. Macro mappings are
  not taken over. From an instrument rack, the first chain is used.
- **Position:** Post (master bus) or Pre (into the amp). **Mix**, **Output**, and
  **Own CPU core** for the whole chain. Own core is off at first: it adds latency,
  and effects that follow the song's tempo need it off.
- The chain is saved with the session. Missing plugins are named and kept.
- Dropped effects now go to this chain. The **ANALOGX** tab works as before, and
  sessions from 0.16.0 open with their effect there.
- No side-chain input for effects in the chain.

Aether NAM Tape (the effect) is unchanged.

## New in 0.16.0: INSTRUMENT slot in Aether NAM MO

**Comps > PLUGINS > INSTRUMENT** (Aether NAM MO only):

- **Choose instrument...** loads any VST3 instrument. The track's MIDI plays it
  and its sound joins Audio In at the start of the chain: the STEMDRIVE console,
  the compressors, the amp, tape and cab all work on it. Its main stereo output
  is used. The AnalogX effect host is on the tab beside it; both can run.
- **Level** and **Instrument on** are automatable. Switching off releases held notes.
- The instrument, its sound and its settings are saved with the session. If it is
  missing on another PC, the panel names it and the session keeps its settings.
- Its latency is reported to the DAW, and Audio In is delayed to match.
- **Drag and drop** onto the plugin window (not onto the STEMDRIVE console view):
  a **.vst3** instrument goes to INSTRUMENT and a .vst3 effect to the ANALOGX tab.
  An Ableton preset or rack (**.adv, .adg**) or a **.vstpreset** brings the first VST3
  instrument and the first VST3 effect in it, with their settings. Ableton's and
  Bitwig's own devices (Operator, Polysynth...) run only inside those DAWs.
- **MIDI 2.0 detail:** velocity finer than 127 steps, and per-note tuning,
  pressure and timbre, reach the instrument when your DAW sends them. The
  instrument decides what it does with them. FMX Spaces in the console take
  velocity in 127 steps: that is the .fmx format's own limit.

Aether NAM Tape (the effect) is unchanged.

## New in 0.15.2: published by NutsoSix

The plugin and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists it under NutsoSix after a rescan.

## New in 0.15.1: Browse no longer freezes

- **Fixed:** in the FMX STEMDRIVE console, clicking **+ insert** or **Browse…**
  could freeze the plugin until you clicked outside the DAW, and then needed a
  second click. The insert menu is now part of the console's page: the first
  click opens it and nothing is blocked.
- **Fixed:** file windows (NAM captures, cab IRs, library folders, VST3 and .fmx
  files) now belong to the window they were opened from and come to the front,
  so they can no longer open behind it.
- The sound and saved sessions are unchanged.

## New in 0.15.0: REFERENCE SYSTEM (the Cab stage's hi-fi speakers)

The Cab stage gets a **Speakers** switch: **Guitar cab (IR file)**, as before,
or **Reference system**. The reference system plays your signal on an
ultra-high-end hi-fi rig in a listening room, the "two million dollar sound
system" kind. It needs no IR file. It's a house model, not measurements of any
one product:

- **Towers**: tall full-range speakers with deep bass extension (flat to
  40 Hz, 18 Hz corner), a touch of lower-mid weight, a relaxed presence region
  so a loud midrange never shouts (-1 dB at 2.8 kHz), and ribbon-tweeter air
  (+1.5 dB from 11 kHz).
- **Amps**: high-power monoblocks behind a very linear preamp. Clean and
  uncompressed, so peaks stay big and quiet passages stay delicate.
- **Room**: early reflections from the side and back walls (7–27 ms), for depth.
- **Stage**: the center stays locked and the sides open up, so the speakers
  "disappear". Bass below 120 Hz stays centered.
- **Wall bass**: the towers stand near the front wall. 0–100 % adds 0 to +5 dB
  below 90 Hz.

IR mix, IR level and Auto level work in both modes. Presence and Low cut are
guitar-cab shaping, so they're off in Reference system mode. Zero latency.
Loading an IR switches Speakers back to Guitar cab. Old sessions keep their
guitar cab. The flow strip shows **REF SYS** while it's active. Aether NAM MO
gets it too.

## New in 0.14.0: Aether NAM MO (multi-out instrument)

A second plugin, **Aether NAM MO**, installed next to Aether NAM Tape (same
installer, on by default). It is the same Aether NAM with the FMX STEMDRIVE
stage's channels on their own DAW outputs:

- **Outputs**: **Output** (the whole Aether chain) + **Ch 1 … Ch 16** (one per
  console channel). No StemDrive Return needed.
- **Input**: the song arrives on **Audio In**, a sidechain input (that is how
  Ableton Live and Cubase feed another track into an instrument). It takes MIDI
  too, so FMX instrument Spaces in the console play.
- **Out** on each console channel: **Direct** (default: only its Ch output),
  **Both** (its Ch output and the console master into Aether's chain), or
  **Master** (only the chain). A Ch output switched off in the DAW falls back
  to Master, and the channel strip says so in red.
- **Lined up**: the Ch outputs are delayed by the latency of the stages after
  the console (NAM oversampling, tape, Volfsabre DAC, Argent look-ahead,
  AnalogX host), so every stem track stays in time with Output. In **Post**
  position only the stages after the amp count.
- Mix and Output of the FMX STEMDRIVE stage act on the console master (the
  chain), not on the Ch outputs.
- The console window shows **MULTI-OUT** and **AUDIO IN** (off in DAW /
  silent / the level) to make DAW routing problems visible.

**Ableton Live**: put Aether NAM MO on a MIDI track and switch the FMX
STEMDRIVE stage on (STEMS view). In its **Sidechain** section set *Audio From*
to the song's track, and set the song track's *Audio To* to *Sends Only*. For
each stem make an audio track: *Audio From* = the MIDI track → **Aether NAM MO |
Ch n**, *Monitor* = In. The MIDI track itself plays Output.

**Cubase**: add Aether NAM MO as an instrument track, activate its outputs in
the instrument's output list, activate *Side-Chain* and route the song's track
to it.

The console copy inside Aether NAM also gets FMX StemDrive 0.1.2's AUDIO IN
readout. Aether NAM Tape (the effect) is otherwise unchanged.

## New in 0.13.1

- Send bus: the console part now publishes its audio thread, so StemDrive
  Return 0.8.0 (in StemDrive Console 0.7.2 / FMX StemDrive 0.1.1) can skip a
  pointless wait when the DAW runs a Return before the console on the same
  thread, and switch to Low after 2 buffers instead of stalling 4. The bus
  layout is unchanged; older Returns still work.

## New in 0.13.0

- **FMX STEMDRIVE** (the STEMS view): the FMX StemDrive console as one stage of the chain.
  - It splits the signal into up to 16 stems: the built-in StemDrive Split (14) or
    Drums (6), or a separator plugin.
  - Each stem gets **Gain 0..+65 dB** (0 dB = the level a NAM capture expects), Drive and
    an SSL-style strip.
  - Each stem gets a Flow `.fmx` Space or a VST3 as its insert. There is also a master
    insert.
- **Pre** (default) puts it first, so the stems console feeds the EQs, comps, preamp and
  NAM models. **Post** puts it right after the amp.
- **Mix** has a latency-aligned dry path, and **Output** runs -24..+12 dB. **OPEN CONSOLE**
  shows the console in its own window.
- Off is a true bypass: no CPU, no latency. Its latency is reported when it is on.
- The console state is saved with the session.

![FMX STEMDRIVE](docs/stems_view.png)
## New in 0.12.0

- **SESSION bar** under every view:
  - **A B C D** snapshots of the whole console (stages, routing, models, IR), recalled
    without a click.
  - **MATCH** plays every snapshot at the same K-weighted loudness, so louder never wins.
  - **DELTA ALL** lets you hear only what the whole chain adds.
  - **AUTO 0 VU** sets True Input so the input sits at -18 dBFS RMS.
  - **IRON / GLUE / MOJO** macros.
- **DRIVE MORPH**: one knob moves the operating point of the whole chain (Clean / Nominal
  / Hot crossfade, model knob, drive, bias memory, tape) for any model type, with a
  loudness lock that holds the level.
- **GENRE ASSIST** (the ASSIST button): listens to 8 s of the song, then sets the real
  knobs (COBALT 120 in M/S, a RACK compressor, DRIVE MORPH, tape, the ARGENT DS limiter)
  toward a genre and delivery target. It measures and corrects the result, and lists every
  move. AMOUNT scales the moves back; REVERT undoes them.

![GENRE ASSIST](docs/genre_assist.png)
![Session Console](docs/session_console.png)
## New in 0.11.0 (includes 0.10.0)

- **State-space EQs**: every band of every EQ is a small analog circuit (its real
  states and poles), converted to digital without high-frequency cramping and with zero
  latency. Passive networks are solved as one circuit, so their bands interact as on the
  hardware.
- **Six EQs** on the EQ button: COBALT 120, **SCARLET** (passive, boost and cut at once),
  **QUARTZ** (stepped, 4 x 21 frequencies, parallel bands), **BASALT** (parallel passive
  tube network with passive filters), **PLATINUM** (reference five-band parametric) and
  **BRASS** (class-A inductor EQ, Classic or JR iron).
- **Compressor RACK** (Comps > RACK): **TITAN 76** (FET), **OPAL** (opto), **GARNET**
  (diode-bridge compressor + limiter, auto recovery), **MERCURY** (PWM, six modes, Drive)
  and **CHROME 25** (VCA: Old / New, THRUST, variable link, auto gain). They run in series
  in "catch and glue" order.
- Every RACK unit has **0 VU calibration** (default -18 dBFS = +4 dBu), a **side-chain
  high-pass** (60-150 Hz), **1x / 2x / 4x oversampling** with an aligned dry path,
  **Mix** and a **level-matched Auto Bypass**.
- **TUNGSTEN**: a variable-bias tube mastering compressor with six rectifiers, tube bias
  and an opto peak catcher.
- Checked against the hardware manuals: release times, limiter flatness and distortion
  specs (see the CHANGELOG). Values with no published spec are marked as estimates there.

![QUARTZ](docs/eq_quartz.png)
![BASALT](docs/eq_basalt.png)
![RACK: CHROME 25](docs/rack_chrome25.png)
![RACK: GARNET](docs/rack_garnet.png)
## New in 0.9.0

- **COBALT 120** (the EQ button in the header): a dual-channel, five-band mastering
  equalizer in the style of the high-voltage-rail German mastering parametrics. Bands
  LF / LMF / MF / HMF / HF cover 10 Hz - 24 kHz with +-20 dB gain, and a **1/4** switch
  gives +-5 dB for fine moves. Each band is **Constant Q** (0.6 - 15) or **Proportional
  Q** (0.08 - 5.8, where the gain range follows the width). Stereo, Dual L/R or
  **Mid/Side**, 41 detents, level-matched **Auto Bypass**, and an Analog option. The
  bells follow their analog curves within 0.15 dB up to Nyquist with zero latency, so
  the air band doesn't cramp at 44.1 kHz. Drag the nodes on the response curve, with an
  optional output spectrum.
- **MASTER METER pop-out**: POP OUT puts the meter in its own always-on-top window, so
  it stays in view while you work on the other pages. DOCK puts it back.

![COBALT 120](docs/cobalt_eq.png)
![MASTER METER window](docs/meter_window.png)
## New in 0.8.0

- **MASTER METER** (the METER button in the header): a loudness and peak meter for
  mastering, to ITU-R BS.1770-4 / EBU R128. It shows Momentary, Short-term and gated
  Integrated loudness, Loudness Range, 4x true peak with holds, PLR / PSR, sample
  peak, RMS, phase correlation, balance and width. A **fine trace** at 10 ms
  resolution covers windows from 10 s to 15 min, with a target band, a true-peak lane
  with your ceiling, and an input overlay to compare In / Out. Delivery targets:
  Streaming -14, Apple -16, EBU -23, ATSC -24, Podcast, Club/CD, Film. Readouts in
  LUFS or LU, plus reset on play and only while playing. Checked against the EBU
  Tech 3341 / 3342 test signals at 44.1, 48 and 96 kHz.
- **AURUM 67**: a twin vari-mu tube limiter in the style of the 670. Compression
  starts softly and the ratio grows with level, with Bias from soft to firm. It has
  the six classic time constants, including the program-dependent 5 and 6,
  Left/Right or Lat/Vert, and Tube and Iron colour that grows with the reduction.
  Twin VU meters with real VU ballistics, a fine GR trace and the live transfer curve.

![MASTER METER](docs/master_meter.png)
![AURUM 67](docs/comps_AURUM67.png)

## New in 0.7.1

- **NAM Manager remembers your library**: the scan is saved, so the list is there
  at once next time, with no rescan. Adding a folder scans only that folder;
  removing one just forgets its files. Rescan only when you change files yourself.
- **GNARLY**: a drive into a resonant 12 dB/oct low-pass (from the Gnarly3 plugin),
  with a live response curve. Put it **Post** (master bus, before the compressors) or
  **Pre** (last stage before the amp). Mix and Output included.
- **ANALOGX HOST**: hosts a VST3 plugin inside Aether's chain, made for
  **AnalogX Genesis**, so its own profiles play inside Aether. One click loads it and
  opens its window; the plugin and its settings are saved with your session.
  **Own CPU core** (on by default) runs the hosted plugin on its own real-time thread,
  in parallel with Aether's NAM models, for a fixed, reported latency of 2 x frame
  (128 samples by default = 5.3 ms at 48 kHz). Pre or Post, Mix and Output.

![GNARLY](docs/comps_GNARLY.png)
![ANALOGX HOST](docs/comps_ANALOGX.png)

AnalogX Genesis is a separate product of its maker, sold and licensed by them; Aether
NAM only loads the plugin you have installed and does not read its profile files.

## New in 0.7.0

- **Gain staging**: **True Input** sets the level of the whole input (dry path too,
  never touched by Auto-gain). The input preamp has its own **Preamp gain**,
  separate from the **NAM drive**, and every band has its own **Drive** knob on its
  NAM input. Auto-gain cancels the preamp, NAM and band drives, so they change tone,
  not level. Old sessions sound the same.
- **NAM Manager**: add your model folders once; files are sorted into stereo pairs,
  left only, right only and mono from their names (`L`, `Left`, `R`, `Right`, ...,
  or Left/Right folders) and capture marks (`-6`, `0dB`, `+6`). **Load to band** puts
  left files on channel 1 and right files on channel 2, each in its capture slot.
  **Organize files** moves them into tidy folders, with **Undo**. With Link L+R on, a
  left file brings its right partner; .nam files can be dropped on the capture slots.
- **ONYX**: a stereo bus compressor in the style of the Dramastic Obsidian (peak/RMS,
  feed-forward/feedback, sidechain HPF, Mid-Side, Colour, auto release and make-up).
- **ARGENT DS**: mastering dynamics in the style of the Weiss DS1 (compressor,
  limiter, wide and split-band de-esser, look-ahead, Average release, sidechain EQ).
- **Volfsabre** gets the features of the standalone VolfSabre: Steroids ratio, stereo
  link, drive, H2/H3 harmonic trims and seven DAC reconstruction filters.

![Comps page](docs/comps_ONYX.png)
![NAM Manager](docs/nam_manager.png)

ONYX and ARGENT DS are house names; the products they are styled after belong to
their makers, who have nothing to do with this project.

## New in 0.6.1

- **GRU on the GPU**: AIDA-X / RTNeural and GuitarML GRU models (both gate
  styles), stacked RNNs and tanh-head LSTMs run on the graphics card, checked
  against the CPU first. GRU-12 to GRU-40: about 1 ms per 512-sample block on a
  512 MB integrated Radeon.
- **Knob models**: GuitarML files captured at several settings of a knob
  (`"input_size": 2`) load; the new **Model knob** picks the setting.
- **Faster GPU for JSON LSTMs**: about 4x faster than 0.6.0, so 40-unit models now
  fit on small iGPUs (~2 ms per block instead of falling back to the CPU).

## Tested on a real model library (0.6.1)

All **143** GuitarML-format models of the AnalogX Genesis profile library (LSTM,
40 hidden units; 8 of them knob-conditioned) were run through the test suite on a
512 MB integrated Radeon (Ryzen 5 4500U):

| | Result |
|---|---|
| Load and play on the CPU | 143 / 143 (none rejected) |
| Accepted on the GPU | 143 / 143 |
| GPU time per 512-sample block | 1.79 to 2.29 ms, average 1.94 ms (budget 4 ms at 48 kHz) |
| Max difference GPU vs CPU | 1.3e-5 worst case, about 6e-7 typical |
| 0.6.0 GPU LSTM engine on the same models | 0 / 143 (about 8.3 ms per block, too slow: CPU fallback) |

## New in 0.6.0

- **GPU WaveNet**: WaveNet captures (A1 standard / lite / feather / nano, most
  custom WaveNets) and LSTM captures run on the graphics card, each one checked
  against the CPU result before it plays.
- **Small GPUs**: 256 MB is enough, so 400 / 512 MB cards and integrated Radeon /
  Intel graphics qualify. On a 512 MB Ryzen laptop iGPU a WaveNet A1 standard
  takes 1.0 ms per 512-sample block.
- **JSON models**: NAM-format `.json`, AIDA-X / RTNeural and GuitarML models
  (LSTM and GRU).
- **Eco CPU**: fast tanh, a WaveNet A1 standard drops from 19.6% to 5.1% of a core
  (difference about -61 dB).

Full history: [CHANGELOG.md](CHANGELOG.md).

## License

GNU Affero General Public License v3 ([LICENSE](LICENSE)); built with JUCE under
its AGPLv3 option. The complete source of each release is attached to the release
as `AetherNam-<version>-source.zip` (build instructions in its `BUILD.md`).
Third-party components: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
