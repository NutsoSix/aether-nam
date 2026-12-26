# Aether NAM changelog

## 0.22.1 — the stems console is a real desk

The FMX STEMDRIVE console (STEMS, Open Console) in Aether NAM Tape, MO and Return
has the same look as FMX StemDrive 0.3.0: painted steel channel modules between
walnut cheeks, knurled knobs with coloured caps, stem names on scribble tape, lit
buttons, LED ladders, long-throw faders with a dB scale and a leather arm rest.

- **New:** a VU meter on the console's master (0 VU = a peak of -8 dBFS).
- **New:** on a high-density screen (150 % scaling and more) the desk scales to the
  window, so a whole strip fits, from Gain to Mute.
- The sound, the parameters and saved sessions are unchanged.

## 0.22.0 — Aether NAM Return, NAM and every effect on each stem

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

## 0.21.0 — REVERB, slowed reverb and room reverb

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

## 0.20.0 — the hosted instrument goes through the NAM and everything (Aether NAM MO)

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

## 0.19.1 — the hosted instrument goes through the stems (Aether NAM MO)

With nothing routed to **Audio In**, the usual case on an instrument track, the STEMDRIVE
console silenced the sound of the **INSTRUMENT** slot, and in the Post position the whole
chain. Now:

- The hosted instrument goes through STEMDRIVE (separators, channels, inserts) and out on
  **Ch 1-16**, with Audio In on or off, in the Pre and the Post position.
- The INSTRUMENT page says whether STEMDRIVE is on. It is off by default: switch it on in
  the STEMS view.
- The console's **AUDIO IN** readout shows the instrument's level while it plays.

Aether NAM Tape (the effect) sounds as in 0.19.0.

## 0.19.0 — TRANSIENT 99, a transient shaper before the compressors, and ASR-10 PITCH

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

## 0.18.0 — MICVAULT, 128 microphones in the chain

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

## 0.17.0 — EFFECT CHAIN in Aether NAM MO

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

## 0.16.0 — INSTRUMENT slot in Aether NAM MO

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

## 0.15.2 — published by NutsoSix

The plugin and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists it under NutsoSix after a rescan.

## 0.15.1 — Browse no longer freezes

- **Fixed:** in the FMX STEMDRIVE console, clicking **+ insert** or **Browse…**
  could freeze the plugin until you clicked outside the DAW, and then needed a
  second click. The insert menu is now part of the console's page: the first
  click opens it and nothing is blocked.
- **Fixed:** file windows (NAM captures, cab IRs, library folders, VST3 and .fmx
  files) now belong to the window they were opened from and come to the front,
  so they can no longer open behind it.
- The sound and saved sessions are unchanged.

## 0.15.0 — REFERENCE SYSTEM (the Cab stage's hi-fi speakers)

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

## 0.14.0 — Aether NAM MO (multi-out instrument)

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

## 0.13.1 — StemDrive Return 0.8.0 support

- Send bus: the console part now publishes its audio thread, so StemDrive
  Return 0.8.0 (in StemDrive Console 0.7.2 / FMX StemDrive 0.1.1) can skip a
  pointless wait when the DAW runs a Return before the console on the same
  thread, and switch to Low after 2 buffers instead of stalling 4. The bus
  layout is unchanged; older Returns still work.

## 0.13.0 — FMX STEMDRIVE

The FMX StemDrive console (FMX Host merged into StemDrive Console) is now one
stage of Aether's chain. The new **STEMS** view (7th view button) holds it;
the flow strip shows it as **STEMS**.

- **What it is**: the whole FMX StemDrive 0.1.0 console. It splits the signal
  into up to 16 stems (the built-in StemDrive Split 14 / Drums 6, or a separator
  plugin such as LALAL.AI or Acon Remix). Every stem gets its own channel with
  **Gain 0..+65 dB** and Drive (Clean / Classic / Asymmetric / Hard, Blend, HPF),
  stem-to-stem Push / Duck keys, and a VST3 or Flow `.fmx` effect Space as its
  insert. There is also a master insert. **OPEN CONSOLE** shows it in its own
  window.
- **Gain 0 dB is unity**: the line level a NAM capture expects. In Pre the stems
  reach Aether's preamp and NAM models at the right level. Turn a stem's Gain up
  for the hot, saturated console sound.
- **Position**:
  - **Pre** (default): the first stage. The stems console feeds the EQs, the
    comps, the preamp and the NAM models, like a console driving the rack.
  - **Post**: right after the amp (NAM, tape, cab, converter), into the bus EQs,
    the bus comps and the limiter.
- **Mix**: dry / console blend. The dry path is delayed by the console's latency,
  so the two stay in time. **Output**: -24..+12 dB after the console.
- **Off is a true bypass**: the console does not run and adds no latency. When it
  is on, its latency (separator plugins, oversampled inserts) is added to what
  Aether reports to the DAW.
- The console's state (separator, channels, Spaces, inserts) is saved with the
  session. Like the AnalogX plugin, it is not part of the A-D snapshots; the
  STEMS parameters (On, Position, Mix, Output) are.
- Aether NAM is an audio effect, so FMX **instrument** Spaces get no MIDI here.
  Effect Spaces work as in FMX StemDrive.
- New parameters: `sd_on`, `sd_position`, `sd_mix`, `sd_output`.
- Tests: 11 new checks: true bypass, position, near-unity level through one
  channel, Output, Mix 0 = dry delayed by the latency, mono bus, StemDrive Split
  (14 channels), latency reported, session restore, processBlock in Pre and Post.

## 0.12.0 — Session Console, DRIVE MORPH, GENRE ASSIST

### The SESSION bar (under every view)
- **A B C D rig snapshots**: each stores the whole console: every stage, routing,
  macros, the loaded NAM captures and the cab IR. The live console is the active
  snapshot. Clicking another one stores the current rig first, then recalls the
  other with a 12 ms fade, a 45 ms hold and a 12 ms fade back, so there is no click.
  An empty snapshot starts as a copy. SLOTS copies or clears snapshots. Snapshots
  are saved with the session.
  - True Input, the compare tools and how the models run (GPU / Eco / Multi-core /
    role) belong to the session, not to a rig.
  - The hosted AnalogX plugin's own state is not part of a snapshot.
- **MATCH**: plays every snapshot at the loudness of the quietest one. For each
  snapshot it measures what the whole chain does to BS.1770 K-weighted loudness
  (output minus input) while that snapshot plays. That keeps the comparison fair
  when the song moves on between two snapshots. It only ever turns down.
  Measured: a rig 6 dB louder is trimmed by 5.99 dB, and A and B play within
  0.12 dB of each other.
- **DELTA ALL**: the output minus the dry input, delayed by the plugin's reported
  latency. You hear only what the whole chain adds or removes: EQs, comps, RACK,
  tape, NAM, sampler and converter. It is exact to the reported latency (test:
  -300 dB error).
- **AUTO 0 VU**: listens until it has heard 3 s of programme (blocks quieter than
  -60 dBFS RMS do not count), then sets True Input so the input sits at -18 dBFS
  RMS (0 VU). Every preamp, NAM capture and RACK unit is calibrated for that
  level. It gives up after 20 s of silence.
- **Macros**:
  - **IRON**: preamp gain +12 dB, NAM drive +9 dB and tape drive +9 dB together.
    Auto-Gain takes the added gain back out (level within 0.2 dB).
  - **GLUE**: lowers the thresholds of CHROME 25, AURUM 67, ONYX and TUNGSTEN by up
    to 12 dB (only the units that are on do anything).
  - **MOJO**: moves toward full tape depth, more tape saturation, supply sag and
    half the sampler morph. It never takes colour away from your settings.

### DRIVE MORPH (MORPH switch and knob on the SESSION bar)
One knob for the operating point of the whole chain, for any model type.
0 % = open, 50 % = the calibrated sweet spot (your gain as set), 100 % = molten.

| Stage | 0 % | 50 % | 100 % |
|---|---|---|---|
| Clean / Nominal / Hot crossfade | Clean | Nominal | Hot |
| Model knob (knob-conditioned models, 20 ms) | 0 % | 50 % | 100 % |
| Preamp / NAM drive | -3 dB | 0 dB | +12 dB |
| Bias memory (sag) depth | 0 % | 35 % | 90 % |
| Bias recovery | 40 ms | 120 ms | 260 ms |
| Tape saturation | 10 % | 40 % | 85 % |

- **How it reads the loaded files** (the button under MORPH shows the result; click
  it to force a profile):
  - a Nominal + Clean or Hot pair = **3-capture**
  - `"input_size": 2` = **knob model**
  - only `.wav` = **linear**
  - NAM metadata `gear_type: "studio"`, or a file name with comp / limit / tape /
    bus / LA-2A / 1176... = **outboard**
- **How each profile pushes**:
  - **Single capture**: above 65 % the bias memory shifts asymmetrically and the
    emphasis eases off, so the top compresses instead of fizzing.
  - **Linear**, and **no model loaded**: the push goes to the preamp and the tape.
  - **Outboard**: stops at +6 dB.
- **Make-up**: the added gain is trimmed by -0.7x. On top of that, the **loudness
  lock** (on by default) learns the chain's K-weighted loudness at 50 % and holds
  it as you morph. Measured at 100 %: within 0.44 dB of the sweet spot, with the
  harmonics 51 dB up.

### GENRE ASSIST (the ASSIST view)
A transparent, deterministic mastering assistant that sets the console's real knobs.

- **LEARN** listens to 8 s of programme and judges the loud part (blocks within 8 dB
  of the loudest). It measures:
  - 5-band balance (SUB, LOW, MID, PRESENCE, AIR, per octave relative to pink noise)
  - loudness, RMS, peak and PLR
  - width, low-end mono (Side/Mid below 120 Hz) and correlation
- Pick a **genre**:
  - West Coast / Boom Bap Hip-Hop
  - Trance / EDM
  - Classic Rock / Grunge
  - Pop / Vocal
  - Acoustic / Jazz
  - Tape / Lo-Fi
- Pick a **delivery target**: -14 / -11 / -9 / -16 LUFS.
- **APPLY** sets the console:
  - True Input to 0 VU.
  - COBALT 120 in Mid/Side, toward the genre balance: 60 % of the difference, at
    most ±4 dB a band. The Sides get a sub cut when the low end is not mono, and
    air for EDM.
  - One RACK unit for the genre's dynamics: GARNET (hip-hop), CHROME 25 with THRUST
    (EDM), CHROME 25 slow attack (pop), OPAL (rock, jazz), MERCURY Bus (lo-fi).
  - DRIVE MORPH, tape (rock: 15 ips NAB; lo-fi: 7.5 ips with wow and flutter).
  - ARGENT DS as the final limiter.
- It then **measures the result three times**. Passes 1 and 2 correct the
  compressor threshold to the target gain reduction (spilling into the unit's 0 VU
  calibration when the threshold runs out of range) and the limiter gain to the
  target. Pass 3 corrects the loudness alone. Test: -13.8 LUFS for a -14 target,
  1.03 dB of reduction for a 1.0 dB target.
- **Every move is listed** (from → to, with the parameter name). The knobs stay
  normal knobs. **AMOUNT** scales every move back toward where the knobs were;
  switches follow at any amount above 0 %. **REVERT** puts everything back.
- The genre balances, PLR windows and flavours are **house estimates**: no standard
  exists for them.

### Other
- The editor is 44 px taller for the SESSION bar. The header has a sixth view
  button, ASSIST.
- Tests: 444 ok. pluginval strictness 5: SUCCESS.

## 0.11.0 — state-space EQs, QUARTZ / BASALT / PLATINUM / BRASS, the compressor RACK, SCARLET, TUNGSTEN (includes the unreleased 0.10.0)

### Every EQ is a state-space circuit now
- All six equalizers run on one **state-space core**. Each band is a small analog
  circuit (its real states and poles). It is converted to the digital domain with
  the matrix exponential and a fit to the analog response, so there is no
  high-frequency cramping at any sample rate, and zero latency.
- Passive networks are solved as one circuit, so their bands interact as on the
  hardware. COBALT 120 and SCARLET moved onto the core and follow their analog
  curves as before (within 0.002 dB of 0.9.0's matched bells).
- The **EQ** view now has six tabs:
  - **COBALT 120** (`cq_*`): the five-band mastering parametric from 0.9.0.
  - **SCARLET** (`pe_*`): a passive mastering EQ (new in 0.10.0). It has six stages
    (LF-, LF+, MF-, MF+, HF-, HF+) with 72 switched frequencies and pots on the
    printed nonlinear scale. Boost and cut work at once on the same band, as in
    passive designs.
  - **QUARTZ** (`qz_*`): a stepped mastering EQ. Four bands with 21 interlaced
    frequencies each (19 Hz - 27 kHz), +-8 dB (0.5 dB steps near zero), bandwidth
    Shelf or 4-20 dB/oct. The bands add to the programme in parallel.
  - **BASALT** (`ba_*`): a parallel passive tube EQ. Four bands, each Boost / Out /
    Cut and Bell / Shelf, with gain 0-20 and bandwidth wide to narrow. The 18 dB/oct
    high-pass (22-220 Hz) and the low-pass (18 k - 6 k) are passive. Tube make-up
    and an output transformer follow (switch: Analog). Two bands boosting the same
    frequency give 20 dB, not 40: one shared node, as in the circuit.
  - **PLATINUM** (`pt_*`): a reference five-band parametric. 15 Hz - 26 kHz, +-15 dB,
    Q 0.4-4, and bands 1 and 5 can shelve. Transparent.
  - **BRASS** (`br_*`): a class-A inductor EQ. It has an 18 dB/oct HPF, a low shelf
    and a mid bell on inductors, and a 12 kHz shelf. Voice **Classic** (the console
    iron) or **JR** (the 500-series iron). The inductors shift when driven. The
    class-A stage and the transformer colour by level (Input drives them).
- Every EQ has Channels (Stereo / Mid / Side), Position (Pre, Post before / after the
  comps), Auto Bypass and Level match.

### The compressor RACK (Comps > RACK)
Five gain-element topologies, each modelled on its hardware class (house names):
- **TITAN 76** (`ti_*`): a FET peak limiter. Feedback design with a fixed threshold
  that rises with the ratio. Attack 20-800 us and release 50 ms - 1.1 s (clockwise =
  faster). Ratios 4 / 8 / 12 / 20:1 and **All** (over-compression). Voice
  **Blue (rev A)** or **Black (LN)**.
- **OPAL** (`op_*`): a tube opto compressor. The threshold (+20 .. -40 dBu) is the
  point of 1 dB reduction. Ratio 2-10:1, attack 0.5-300 ms, release 0.05-10 s.
  **Fixed** (1 ms / 50 ms), **Manual**, or **Fix/Man**: short peaks recover fast,
  long passages at the Release setting. The light cell keeps a slight memory.
- **GARNET** (`ga_*`): a diode-bridge compressor plus limiter.
  - Compressor: ratio 1.5-6:1 (soft, progressive), attack 3 / 6 ms (slow keeps
    the lows under 100 Hz out of the detector), and recovery 100 ms - 1.5 s or
    auto **A1** (100 ms / 2 s) and **A2** (50 ms / 5 s).
  - Limiter: +4 .. +15 dBu, attack 2 / 4 ms. Stereo link.
- **MERCURY** (`me_*`): a pulse-width (PWM) compressor. The PWM gain element is linear
  at any speed, so only **Drive** adds colour. Six house modes: Silk, Open, Crush,
  Peak, Bus, Shine.
- **CHROME 25** (`cr_*`): a VCA bus compressor with an RMS detector.
  - **Old** (feedback, smooth) or **New** (feed-forward, harder); Hard / Med / Soft knee.
  - **THRUST**: the inverse pink-noise slope before the detector (Loud: -15 dB at
    20 Hz, +15 dB at 20 kHz), for more punch and less pumping.
  - **L/R Link** IND, 50-100 %, with HP / LP / BP link filters. **Auto** make-up keeps
    a +4 dBu programme at +4 dBu.
- Every RACK unit has the studio workflow tools:
  - **0 VU calibration** (which dBFS is 0 VU = +4 dBu; default -18 dBFS). Thresholds,
    knees and colour respond in dBu, as on the hardware.
  - A **side-chain high-pass** (60-150 Hz), so the kick and bass stop pumping.
  - **Oversampling** 1x / 2x / 4x around the whole nonlinear unit. The dry path is
    filtered the same way, so **Mix** (parallel compression) stays aligned.
  - **Level-matched Auto Bypass**.
- The units run in series in "catch and glue" order: TITAN catches the peaks,
  MERCURY, GARNET and OPAL follow, and CHROME glues last. Each can sit Post (master
  bus) or Pre (into the amp).
- Feedback detectors are solved implicitly every sample, so even infinite ratios with
  30 us attacks stay stable.

### TUNGSTEN (Comps > TUNGSTEN, new in 0.10.0)
- **TUNGSTEN** (`tu_*`): a variable-bias tube mastering compressor.
  - Two tubes in parallel (remote and sharp cutoff), with Tube Bias Low / Mid / High.
  - A six-way rectifier (germanium, LED, silicon). Its attack and release come from
    the published table, 0.1 ms / 20 ms up to 220 ms / 5 s.
  - An opto peak catcher, side-chain EQ presets, AirBass / Tape Roll-Off output
    filters, Link and Auto Bypass.

### Measured
- The engines follow their analog circuits within 0.3 dB.
- TITAN's release is 52 ms and 1.1 s at the ends (manual: 50 ms .. 1.1 s), and its THD
  while limiting is 0.31 % (manual: < 0.5 %).
- GARNET's limiter output moves 0.16 dB for a 10 dB step. Its THD is 0.057 % with no
  reduction and 0.038 % compressing hard (manual: < 0.075 % / < 0.2 %).
- 4x oversampling lowers Drive's aliasing by 47 dB.
- Values that come from no published specification are estimates. They include the
  stepped units' bandwidth-to-Q maps, BRASS's shelf / mid Q, BASALT's network values,
  the MERCURY modes, CHROME's Med / Soft knees and THRUST Med, the per-ratio TITAN
  thresholds, and all distortion amounts.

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
