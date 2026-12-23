# dm-Seq — User Manual

**A 16-step MIDI sequencer that grooves.** A plugin by DM Audio.

For dm-Seq 0.0 · December 2026 edition · DRAFT

> [!NOTE] Draft for review
> Written from Dave's code and TTL (`davemollen/dm-Seq` `680b9ca`, the store's pin), his posts in the forum thread
> (#1, #17, #25, #34, #54, #61, #66, #77), the panel and the MOD Wiki (transport). Nothing in it was tried on a unit yet. The "To check" boxes
> mark what needs a unit, a listen or Dave's answer.

## 1. What dm-Seq does

dm-Seq is a **step sequencer**: a row of 16 steps that it plays one after the other, over and over, sending a **MIDI
note** for each step. It makes no sound of its own. Connect it to a synth or any instrument plugin that takes MIDI, and
that instrument plays the pattern.

Every step has its own **pitch**, **velocity** (how hard the note is played), **length**, **chance** (how likely it is
to play at all) and **MIDI channel**, plus a **gate** pad that switches the step on or off. Around the steps you choose
how many there are (1 to 16), how fast they go, in what **order** (forward, backwards, back and forth, or one of five
random orders) and how much **swing** they have.

The tempo comes from one of three **clock modes**: the pedalboard's tempo and transport (**Host Sync**), the plugin's
own BPM (**Free Running**), or a **Trigger** button that moves one step each time you press it. A MIDI keyboard can
transpose the whole pattern while it plays.

> [!NOTE] Good to know
> dm-Seq only sends and receives MIDI: it has no audio input or output. Put an instrument after it (its MIDI out into
> the instrument's MIDI in). **All 16 gates are off when you add it**: switch some on, or you hear nothing.

## 2. Quick start

1. **Add dm-Seq and an instrument** to a pedalboard. Connect dm-Seq's **MIDI out** (right) to the instrument's MIDI
   input, and the instrument's audio outputs to the pedalboard outputs.
2. **Set Clock Mode to Free Running.** dm-Seq now runs on its own BPM (120 to start with), whatever the transport does.
3. **Press some gate pads** in the lower row (for example 1, 3, 5 and 7). Each pad you light is a step that plays.
4. **Turn the Pitch knobs** of those steps. The value under each knob is the note it plays (C3 to start with).
5. **Press Velocity, Length or Chance** at the left of the knobs: the same 16 knobs now set that value for each step.
6. **Turn Swing up** a little to give the pattern a shuffle.

**The one trick to learn:** the 16 knobs edit one thing at a time. **Pitch, Velocity, Length, Chance and Channel** at
the left choose which. If a step plays the wrong way, check its value on each page, not only on Pitch.

> [!NOTE] To check
> On a unit: steps 1 to 6 as written (Free Running starts at once; lit pads light as on the screenshot).

## 3. The controls

<figure class="annotated">
<div class="stage">
<img src="images/dm-seq-panel.webp" alt="The dm-Seq panel, controls 1 to 16">
<span class="pin" style="--x:3.4%;--y:21.0%">1</span>
<span class="pin" style="--x:11.6%;--y:9.0%">2</span>
<span class="pin" style="--x:11.6%;--y:57.0%">3</span>
<span class="pin" style="--x:3.4%;--y:66.0%">4</span>
<span class="pin" style="--x:73.7%;--y:15.2%">5</span>
<span class="pin" style="--x:80.4%;--y:14.7%">6</span>
<span class="pin" style="--x:73.7%;--y:36.4%">7</span>
<span class="pin" style="--x:80.4%;--y:38.8%">8</span>
<span class="pin" style="--x:73.8%;--y:55.0%">9</span>
<span class="pin" style="--x:80.4%;--y:56.6%">10</span>
<span class="pin" style="--x:83.7%;--y:11.1%">11</span>
<span class="pin" style="--x:83.7%;--y:22.6%">12</span>
<span class="pin" style="--x:83.7%;--y:34.3%">13</span>
<span class="pin" style="--x:83.7%;--y:45.9%">14</span>
<span class="pin" style="--x:83.7%;--y:57.4%">15</span>
<span class="pin" style="--x:77.0%;--y:84.8%">16</span>
</div>
<figcaption>The panel as it starts: Pitch page, every step on C3, all gates off.</figcaption>
</figure>

> [!NOTE] To check
> Pin positions, placed by hand on the 1185 × 495 screenshot: check that none hides a label.

### The steps

| # | Control | What it does |
| ----- | ----- | ----- |
| 1 | **Pitch · Velocity · Length · Chance · Channel** | Choose what the 16 step knobs set. Only one page shows at a time. |
| 2 | **Step knobs** (16) | The value of each step for the page chosen at 1, shown under the knob. Top row steps 1–8, bottom row 9–16. The step that is playing lights up. |
| 3 | **Gate pads** (16) | Switch each step on or off. A step that is off plays no note. All off to start with. Same layout as the knobs. |
| 4 | **Trigger** | In Clock Mode **Trigger**, each press moves to the next step and plays it. Greyed out in the other modes. |

The five pages of the step knobs:

* **Pitch** (0 to 127, the note names show under the knobs; C3 = 60 to start with). The note the step plays.
* **Velocity** (0 to 127; 127 to start with). How hard the note is played: low is soft, high is loud, on most
  instruments. **0 silences the step**, as if its gate were off.
* **Length** (0.01 to 16 times the step; 1 to start with). How long the note lasts. Low: a short, clipped note. 1: the
  note lasts the whole step. High: the note keeps sounding over the next steps, so notes overlap. Not used, and greyed
  out, in Clock Mode Trigger.
* **Chance** (0 to 100 %; 100 % to start with). How likely the step is to play each time it comes round. 100 %: always.
  50 %: one time in two, at random. 0 %: never.
* **Channel** (1 to 16; 1 to start with). The MIDI channel of the step's note, so one sequence can play up to 16
  different instruments.

### The sequence

* **Swing** (0 to 100 %; 0 to start with). Delays every second step. 0: straight. High: a lopsided, shuffling groove.
  At 100 % those steps come half a step late.
* **Steps** (1 to 16; 16 to start with). How many steps the sequence has before it goes round again.
* **Transpose** (−48 to +48 semitones; 0 to start with). Moves the whole pattern up or down. A note held on a MIDI
  keyboard overrides it (section 4).
* **Step Offset** (0 to 15; 0 to start with). Moves where the sequence starts: at 2, the pattern starts from step 3.
* **Panic** (button). Stops every note on every channel (section 4).
* **BPM** (20 to 280; 120 to start with). The tempo in Clock Mode **Free Running**. Greyed out in the other modes.

| # | Control | What it does |
| ----- | ----- | ----- |
| 5 | **Swing** | See above. |
| 6 | **Steps** | See above. |
| 7 | **Transpose** | See above. |
| 8 | **Step Offset** | See above. |
| 9 | **Panic** | See above. |
| 10 | **BPM** | See above. |
| 11 | **Step Duration** | How long each step is: 64th, 32nd, **16th** (to start with), 8th, Quarter, Half or Whole note. |
| 12 | **Clock Mode** | **Host Sync** (to start with): follows the pedalboard's tempo and transport. **Free Running**: runs on the BPM knob. **Trigger**: moves one step each time Trigger is pressed. |
| 13 | **Order** | The order the steps play in (below). |
| 14 | **Repeat Mode** | **Legato** (to start with): when a note repeats, it is tied to the one before instead of played again. **Retrigger**: a repeated note is stopped and played again. |
| 15 | **MIDI Input Channel** | The channel dm-Seq listens to for transposition: **All Channels** (to start with) or one channel, 1 to 16. |
| 16 | **On / Off** | Turns the sequencer on or off. Off, it stops its notes. |

The jacks: **MIDI in** at the left (a keyboard or controller, for transposition), **MIDI out** at the right (to the
instrument).

### Order

| Order | What it does |
| ----- | ----- |
| **Forward** (to start with) | 1, 2, 3 … to the last step, then again. |
| **Reverse** | From the last step back to 1. |
| **Alternate** | One pass forward, the next backwards, and so on. |
| **Pendulum** | Back and forth, without playing the end steps twice. |
| **Random** | Any step each time; a step can come twice in a row. |
| **Shuffle A** | Every step once per pass, in a new random order each pass. |
| **Shuffle B** | As Shuffle A, but a new pass never starts with the step the previous pass ended on, so no step plays twice in a row. |
| **Brownian** | A random walk: each time it moves on a step (one time in two), stays (one in four) or goes back one (one in four). |
| **Either Way** | Each pass goes forward or backwards, at random. |

## 4. Special features

### Transpose from a MIDI keyboard

Connect a keyboard or a MIDI controller to dm-Seq's **MIDI in** and hold a note: the whole pattern moves by the distance
between that note and **C3**. Hold C4 and it plays an octave up; hold G2 and it plays a fourth down. This takes over from
the **Transpose** knob while a note is held.

* Hold several notes and the **last one** counts. Let it go and the one you held before takes over.
* Let every note go and the **Transpose** knob is back in charge.
* A **sustain pedal** (MIDI CC 64) keeps the note held after you lift your finger.
* **MIDI Input Channel** chooses whether dm-Seq listens on every channel or only one: useful when two dm-Seqs are on the
  same pedalboard and only one should follow the keyboard.

> [!NOTE] To check
> On a unit with a keyboard: C3 = no change, C4 = an octave up (Dave, post #66; the code adds note − 60).

### Panic

Notes can keep sounding when a cable is changed or a note-off is lost. **Panic** sends, on all 16 MIDI channels, sustain
off (CC 64 = 0), All Notes Off (CC 123) and All Sound Off (CC 120), so the instruments after dm-Seq go quiet.

## 5. Recipes

The values are the ones under the knobs. Gates not named are off.

> [!NOTE] To check
> These recipes are mine (Claude), built from what the controls do, not from Dave or a listen. Try them on a unit, keep
> the ones that sound good, or replace them with Dave's.

### An eight-step bassline

**Steps 8 · Step Duration 16th · Order Forward · Repeat Mode Retrigger.** Gates 1–8 on. Pitch: C2, C2, C3, C2, D#2, C2,
A#1, G2. Velocity 127 on steps 1 and 5, 90 on the others. Length 0.5 everywhere.

A tight, pumping line in C. The two loud steps mark the beat; Length 0.5 keeps the notes short so they bounce.

### An arpeggio that turns around

**Steps 4 · Step Duration 16th · Order Pendulum.** Gates 1–4 on. Pitch: C3, D#3, G3, A#3. Then hold notes on a MIDI
keyboard to move it.

Four chord notes going up and down. The keyboard plays the root and dm-Seq plays the chord around it.

### A line that never plays the same way twice

**Steps 16 · Step Duration 16th · Order Shuffle B · Swing 25 %.** Gates all on. Pitch: notes of one scale (for example
C, D#, F, G, A# over two octaves). Chance 100 % on steps 1, 5, 9 and 13, 60 % on the others.

The four steps that always play keep a pulse; the rest come and go, in a new order every pass.

### Two sequencers, two lengths

Two dm-Seqs, both in **Host Sync** and both going to the same instrument (or to two). The first with **Steps 16**, the
second with **Steps 12** or **5**.

The two patterns line up again only every few bars: a polyrhythm from two simple patterns (Dave's idea, post #1).

### Step through it with a footswitch

**Clock Mode Trigger · Repeat Mode Retrigger.** Assign **Trigger** to a footswitch. Gates 1–4 on, four notes of a
melody.

Each press plays the next note, and the note lasts until the next press: you play the melody's rhythm with your foot.

## 6. Tips

**Save patterns as snapshots.** Snapshots of a pedalboard keep dm-Seq's steps, gates and settings, so you can store
several patterns and switch between them, from a MIDI controller too (Dave, post #61).

**One sequence, several instruments.** The **Channel** page sends each step on its own MIDI channel. Set each instrument
to its channel and one sequence plays them all.

**Start the transport with a footswitch.** In Host Sync, dm-Seq plays only while the transport plays. The transport's
play/stop control can be assigned to any actuator, like a plugin control, so a footswitch can start and stop the
sequence in time with the rest of the pedalboard. The tempo is set in the same Transport dialog, or comes from an
external MIDI device or Ableton Link ([MOD Wiki: Using time based parameters](https://wiki.mod.audio/wiki/Tutorial:_Using_Time_Based_Parameters)).

**Off keeps its place.** With the sequencer off (16), it stops its notes but keeps counting the steps in Host Sync and
Free Running, so it comes back in time.

> [!NOTE] To check
> "Off keeps its place": from the code (the steps advance whatever the on/off state), not tried on a unit.

**Lists with more than two choices can't be learned over MIDI.** Clock Mode, Order, Step Duration and the other lists
can be assigned to the device's controls, but MIDI learn doesn't offer them (Dave, post #54: a platform limit, the same
in other plugins).

**Panic and Trigger take no CV.** The MOD platform doesn't assign CV to trigger buttons (Dave, post #77). A plugin that
sends CC 123 (All Notes Off) from CV, such as *the infamous mindi*, can stand in for Panic.

## 7. Questions & answers

### Nothing comes out.

Check, in this order: some **gates** are on (all are off when you add it); dm-Seq's **MIDI out** goes to the
instrument's MIDI in; the instrument's audio reaches the outputs; the sequencer is **on** (16). On the Velocity page, a
step at 0 is silent; on the Chance page, a step at 0 % never plays. In **Host Sync**, dm-Seq only plays while the
pedalboard's transport is playing, and **the transport is stopped by default**: click the **Transport** control at
the bottom of the web interface and press **PLAY** in the dialog that opens.

### It plays, but nothing happens when I press Trigger.

Trigger only works in Clock Mode **Trigger**. In the other modes it is greyed out.

### Notes keep sounding.

Press **Panic** (section 4). A long **Length** (above 1) also lets notes ring into the next steps on purpose: bring it
down if that is not what you want.

### Can it play chords?

No: it is a monophonic sequencer, one note per step. With a Length above 1 the notes overlap, so two or more can sound at
the same time.

### Swing sounds different after an update.

Since Dave's release of 2025-09-27, Swing is a percentage. A pedalboard saved before that with Swing above 0 needs Swing
set again by hand (Dave, post #66).

### Does it have audio inputs or outputs?

No. dm-Seq only sends and receives MIDI.

## 8. Specifications

| Field | Value |
| ----- | ----- |
| Type | MIDI step sequencer (LV2) |
| Steps | 1 to 16 |
| Inputs | MIDI in: notes and sustain (CC 64) for transposition; the host's tempo and transport |
| Outputs | MIDI out |
| Audio | None |
| Platforms | MOD Dwarf, MOD Duo X, MOD Duo |
| Developer | DM Audio (Dave Mollen) |
| License | GPL-3.0 |
| Source code | [github.com/davemollen/dm-Seq](https://github.com/davemollen/dm-Seq) |
| Forum thread | [New plugin: dm-Seq](https://forum.mod.audio/t/new-plugin-dm-seq/12724) |
| Version | 0.0 (the version of the plugin this manual is for) |

> [!NOTE] To check
> Version: the TTL has no minor/micro version, so the device shows 0.0. Dave sets the release version; change it here and
> in `manual.json`. Platforms: not yet tested on our units.
