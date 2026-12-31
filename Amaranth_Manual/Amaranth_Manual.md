# Amaranth

## What it is

Amaranth is a granular sampler by Joep Vanlier (Saike), MIT licence. It records the audio that comes into its track and plays it back as many short overlapping grains, controlled by MIDI notes. This manual describes version 0.32 in this repository, which adds two controls to the original: the **Seed**, which makes the random parts of the sound repeatable, and **MPE**, which makes every note play with its own pitch bend, pressure, slide and lift (see the chapters Seed and MPE). It also adds a **Volume** knob at the end of the grain strip, and keeps the sample in the project by default (Store sample in preset).

Hold the mouse over any control to see a short hint next to it.

## How it works

Amaranth keeps a buffer of the most recent audio on its track: about 5.5 seconds at 48 kHz, 5.9 seconds at 44.1 kHz. The waveform at the top of the window shows that buffer. Grains are short pieces read from it, each with its own window (fade in and out), speed, direction and pan. Many grains at once give a texture; the grain controls decide how dense, how scattered and how pitched it is.

The signal path:

1. The track input (plus Feedback, if set) is written into the buffer, unless Freeze is on.
2. The grains read from the buffer.
3. Pre-Gain, then Filter 1, then Filter 2.
4. Post-Gain, then the amplitude envelope (if on), then Volume.

MIDI notes set the pitch (Follow MIDI pitch), start the amplitude envelope and restart the two modulation envelopes. The MIDI is passed on to the next plug-in unchanged.

**What you need on the track:** audio to granulate, and MIDI notes to play it. Put an audio item (or a live input) and a MIDI item on the same track, or send audio to the track. With the amplitude envelope off, which is the default, Amaranth sounds all the time, notes or not; the notes then only change the pitch.

## The window

![Amaranth while a sound plays into it: the buffer at the top right, the grain strip under it, ENVELOPE 1 and ENVELOPE 2 at the bottom, the amplitude envelope, pitch, gains and filters in the left column.](images/window.png)

- **Top right:** the waveform (the buffer), with the loop region, the position bar and the grains drawn on it. Inside it, at the left: Freeze, Store sample in preset, the maximum number of grains, HQ, Seed and MPE. At the right: RESET and CROP.
- **Under the waveform:** the grain strip (Position to Max Octave, then Volume).
- **Under the grain strip:** ENVELOPE 1 and ENVELOPE 2.
- **Left column:** the amplitude envelope, Pitch and Ref Note, Pre-Gain and Post-Gain, Filter 1 and Filter 2.

### Knobs

| Action | Result |
|---|---|
| Drag up / down | Change the value |
| Ctrl + drag, Shift + drag | Finer steps |
| Scroll wheel | Very fine steps |
| Double-click | Back to the default value |

Every knob value is also a REAPER parameter, so it can be automated.

### Small toggles

The small square at the top right of some knobs is a toggle that changes how that knob works (for example Variance absolute or relative). Click to switch it.

## The buffer (waveform area)

| Control | What it does |
|---|---|
| **Start / End bars** (light vertical lines) | Drag them to set the loop region: the part of the buffer the grains read from. Position runs from Start to End. |
| **Position bar** (purple) | Drag it to set Position, the same as the Position knob. |
| **Markers** | Right-click in the waveform to add a marker (up to 20), right-click a marker to remove it. When an envelope modulates Position, the markers appear as numbered lines in that envelope, so you can draw the envelope to hit those spots. |
| **Freeze** | Stops recording: the buffer holds what is in it, and the grains keep playing it. Off: the buffer keeps filling with the input, so the grains play the last few seconds of the track. |
| **Store sample in preset** | Saves the buffer with the preset and the project, so a frozen sound comes back when the project is opened. It makes the project file and the load and save time considerably larger. In this repository it is on for a new instance, so a project copied to another computer still has its sound; an instance saved earlier keeps its own setting. |
| **15 / 30 / 45 / 60** | The maximum number of grains at once. More grains give denser sounds and use more CPU. |
| **HQ** | High-quality resampling of the grains. Costs a lot of CPU. |
| **RESET** | Empties the buffer and gives it its full length again. |
| **CROP** | Shortens the buffer to the loop region. |

**Loading a file.** Drop a WAV file onto the Amaranth window to load it into the buffer (up to the buffer length). Switch Freeze on first, or the input overwrites it right away. The file is read as it is, without sample-rate conversion: a stereo WAV at the project's sample rate plays as expected.

## The grain strip

| Control | Range | What it does |
|---|---|---|
| **Position** | 0 to 1 | Where in the loop region the grains read. Can be modulated. |
| **Variance** | 0 to 1000 % | Random spread of the read position per grain, as a percentage of the grain size. Toggle: absolute variance, not tied to the grain size. |
| **Size [ms]** | 40 to 300 ms | Length of each grain. Can be modulated. Toggle: keep the grain size when the pitch changes. |
| **Overlap** | 0 to 93 % | How much grains overlap. Higher gives denser, more constant sounds. Toggle: **Distance**, the time between grains in ms (1 to 500 ms), not tied to the grain size; this can run out of grains. |
| **Stochasticity** | 0 to 1 | Randomness of the grain timing. 0 = grains at regular intervals. |
| **Detune** | 0 to 1 | Random speed difference per grain, heard as detune. |
| **Pan Spread** | 0 to 1 | Random pan per grain. 0 = all grains in the centre. |
| **Reverse** | 0 to 1 | The chance that a grain plays backwards. |
| **Feedback** | 0 to 1 | Feeds the output back into the buffer. With Freeze on, the feedback goes into a separate buffer with its own grains, so the frozen sound stays as it is. |
| **Grain shape** | 5 shapes | The window of each grain: Flat-Top, Peaky, Spaced, Rise, Decay. The knob shows the shape. |
| **Min Octave / Max Octave** | -4 to 4 | With the toggle on (octaving), each grain picks a random octave between Min and Max. |
| **Volume** (added in this repository) | off to +12 dB | The output level, after Post-Gain and the amplitude envelope, default 0 dB. All the way down (-60) is off. Double-click: 0 dB. A REAPER parameter of its own (Volume), so it has its own automation; a change glides over 10 ms, so turning it does not click. |

## Pitch and gain (left column)

| Control | What it does |
|---|---|
| **Pitch** | Grain speed, 0.125x to 2x (default 1x). Can be modulated. |
| **Follow MIDI pitch** (toggle on Ref Note) | On: the pitch follows the MIDI notes. When several notes are held, each grain picks one of them, so a chord sounds as a chord. |
| **Ref Note** | -48 to 48 semitones. The note that plays the buffer at its own pitch is middle C (60) plus Ref Note. |
| **Pre-Gain** | -32 to 32 dB before the filters. Drives the non-linear filters harder. Can be modulated. |
| **Post-Gain** | -32 to 32 dB at the output. Can be modulated. |

## Amplitude envelope

The toggle switches the envelope on. Off (default): Amaranth sounds all the time. On: a note-on starts **Attack**, then **Decay** to the **Sustain** level while a note is held, and **Release** after the last note-off. Attack, Decay and Release are in ms; Sustain in %.

The amplitude envelope does not respond to velocity. To make velocity change the loudness, route an envelope with VEL on to Post-Gain (see Modulation), or switch MPE on.

With MPE on, the envelope works per note and is always on; the toggle then has no effect (see MPE).

## Filters

Two filters in series, each with **Cutoff**, **Reso** and a type box: -, LP, BP, HP, LP NL, BP NL, HP NL, 303, Voodoo, Modulatrix, Vowel, Monstro. "-" is off. NL means non-linear: the filter saturates, more so with a higher Pre-Gain. Cutoff and Reso can be modulated.

### Filter 1 memories (added in this repository)

The small box next to Filter 1's **Cutoff** has four choices: **-** (nothing), **1** (ENVELOPE 1), **2** (ENVELOPE 2) and **M** (MPE: CC74 per note, see the chapter MPE). Each choice has its own memory of Filter 1's **type**, **Cutoff**, **Reso** and **range** (the ring).

- Switch the box, and the type box and the two knobs take that choice's settings. Switch back and your earlier settings return. Only the chosen memory sounds.
- Each memory has its own REAPER parameters, so each can have its own automation envelope:

| Box | Parameters in REAPER |
|---|---|
| - | F1/- Type, F1/- Freq, F1/- Resonance |
| 1 | F1/1 Type, F1/1 Freq, F1/1 Resonance |
| 2 | F1/2 Type, F1/2 Freq, F1/2 Resonance |
| M | F1/M Type, F1/M Freq, F1/M Resonance |

- In REAPER's parameter list, F1/- comes with the other stock parameters, before F2; F1/1, F1/2 and F1/M follow Env1 Loop End. They cannot sit directly under F1/- without renumbering Amaranth's own parameters, which would break automation in older projects.

- The first time you choose 1, 2 or M, that memory starts with the settings you have at that moment. In a project made before the memories existed, each starts from the F1 settings.
- The ranges and memories are saved with the project and with presets.
- Automation on a memory that is not chosen keeps its values up to date for when you switch to it.
- The box next to Reso (-, 1, 2) is one setting for all memories; only the Reso value itself is kept per memory.

Filter 2 has no memories.

## Modulation: ENVELOPE 1 and ENVELOPE 2

Nine controls can be moved by an envelope: Position, Size, Pitch, Pre-Gain, Post-Gain, and Cutoff and Reso of both filters. Each has a small box next to it, showing "-" when nothing is linked.

- Right-click the box and choose 1 or 2 to link ENVELOPE 1 or ENVELOPE 2. Filter 1's Cutoff box also offers M (see Filter 1 memories and MPE).
- Left-drag the box to set the range of the modulation: up for a positive range, down for a negative one. The knob shows the range as a second ring, starting at the knob's pointer: clockwise from the pointer means the modulation raises the value, anticlockwise means it lowers it.

### Drawing an envelope

| Action | Result |
|---|---|
| Right-click | Add or delete a node |
| Drag a node | Move it |
| Drag (when zoomed) | Scroll |
| Scroll wheel | Zoom |
| Double-click, or Alt + drag | Change the curve type of a segment |
| Ctrl + drag | Enter values step-sequencer style |
| Drag the edges of the shaded area | Set the loop region of the envelope |

The slider under the envelope sets its length in measures, from 1/16 to 1024, at the project tempo.

### The buttons above an envelope

| Button | What it does |
|---|---|
| **SOFT** | Softens the envelope. |
| **TRIG** | Restarts the envelope at every note-on. Off: the envelope runs freely. |
| **LOOP** | Loops the shaded area also after the note is released. Without LOOP the envelope loops only while a note is held. |
| **BIDI** | Loops back and forth. |
| **VEL** | The note's velocity scales the envelope. |
| **SNAP** | Nodes snap to the grid. |
| **RESET** | Puts the envelope back to the standard shape. |
| **RAND** | Draws a random envelope. With a Seed, the same press gives the same envelope (see Seed). |

## Seed (added in this repository)

The Seed box sits at the bottom left of the waveform area, with the MPE box under it. It shows "Seed free" or "Seed" and a number.

| Action | Result |
|---|---|
| Drag up / down, or scroll | Change the seed (Shift: steps of 10) |
| Ctrl + click | A new random seed |
| Alt + click | Free (0) |

**Free (0):** Amaranth behaves as the original. Every grain is new random every time you play, so two renders of the same project differ.

**Seed 1 to 9999:** the random choices of the grains are worked out from the note that is playing, not drawn by chance. The covered choices are speed spread (Detune), Reverse, Pan Spread, position variance, Stochasticity, the octave choice, and the choice of which held note a grain follows. A note gives the same grains:

- wherever you place it in the project;
- wherever playback starts;
- in a render, the same as you heard.

Three things decide which grains a note gets:

- **The Seed at the note-on.** The Seed is a parameter, so it can have an envelope in REAPER. A step in that envelope gives a passage its own variant, and going back to an earlier value brings that variant back exactly. The Seed is read at the note-on: a change in the middle of a note acts from the next note.
- **The velocity.** Another velocity gives other grains. With MPE off, a difference of a few steps is not heard in the loudness (the amplitude envelope ignores velocity), so it is a way to vary a repeated note. With MPE on, velocity also sets the loudness.
- **The pitch.** Every pitch gets its own grains.

Notes that start on the same sample (a chord) count together, in any order. With a seed, a new grain starts on every note-on.

With a seed the envelope RAND button gives the same sequence of envelopes for the same seed, counted from when the effect was loaded.

**What still changes the sound of a moved note:**

- The input under the note. The grains read the buffer, so the sound is the same only when the buffer is: use Freeze, or move the audio with the note.
- Overlapping notes. Each grain picks one held note to follow; moved into another overlap, the picks change.
- Grains still running at the note-on (up to one grain length) come from before it.
- Before the first note after the play start, the grains follow the position in the project. With the amplitude envelope off, Amaranth sounds there too.
- A play start in the middle of a note: REAPER does not send that note-on, so the note is not heard as written until the next note-on.
- Envelopes with TRIG off run on their own clock, not tied to the notes or the project. Keep TRIG on for a repeatable result.

## MPE (added in this repository)

MPE (MIDI Polyphonic Expression) gives every note its own MIDI channel, so each note can have its own pitch bend, pressure and slide. MPEcreator writes such takes; an MPE controller plays them.

**MPE off:** Amaranth works as described in the other chapters. **MPE on:** every MIDI channel is one voice, and every grain belongs to the voice it was started for. A new grain picks one of the notes that are held or still in their release.

### All MPE changes at a glance

| Part | Stock Amaranth | With MPE on |
|---|---|---|
| MPE box | Not there | Under the Seed box: "MPE off" or the bend range, 1 to 96 semitones |
| Notes and channels | All channels play one sound | Every channel is one voice; each grain belongs to its note |
| Pitch bend | Ignored | Bends each note's grains while they sound, by the range of the MPE box |
| Velocity | Ignored by the amplitude envelope | The loudness of each note (velocity squared) |
| Pressure | Ignored | The loudness of each note, multiplied with the velocity |
| CC74 | Ignored | The brightness of each note, through Filter 1 on M |
| Lift | Ignored | The release of each note: 8 times shorter to 8 times longer |
| Channel 1 | An ordinary channel | The manager channel: its bend, pressure and CC74 work on all notes |
| Amplitude envelope | One for all, and only when its toggle is on | One per note, always on |
| Filter 1 | One filter after all grains | On M: one filter per note, moved by its CC74 |
| Filter 1 settings | One set of Type, Cutoff and Reso | A memory per box choice (-, 1, 2, M), each with its own REAPER parameters, with MPE on or off (see Filter 1 memories) |

### The MPE box

The MPE box sits under the Seed box, at the bottom left of the waveform area. It shows "MPE off", or the pitch bend range when MPE is on, for example "MPE ±48".

| Action | Result |
|---|---|
| Drag up / down, or scroll | Change the bend range, 0 to 96 semitones (Shift: steps of 10). 0 is off. |
| Ctrl + click | 48, the MPE default and the range MPEcreator uses |
| Alt + click | Off |

Set the range to the one your take or controller uses; with MPEcreator that is the pitch bend range in its Settings.

### Per note: the five dimensions

| Dimension | What it does |
|---|---|
| **Pitch** (pitch bend) | Bends that note's grains while they sound, so a curve glides instead of stepping from grain to grain. |
| **Velocity** (strike) | The loudness of that note's grains: 127 = 0 dB, 100 = −4 dB, 64 = −12 dB, 30 = −25 dB. |
| **Pressure** (channel pressure) | Also the loudness of that note's grains, multiplied with the velocity, so each note of a chord swells on its own: 127 = full, 64 = about half, 0 = silent. Until a pressure message arrives for a note, it has full pressure, so takes without pressure still sound. |
| **CC74** (slide) | The brightness of that note, through Filter 1 per note (see CC74 and Filter 1). Each channel's CC74 moves only its own note. |
| **Lift** (note-off velocity) | The release of that note: 64 = the Release knob, 127 makes it 8 times shorter, 1 makes it 8 times longer, 85 halves it, 43 doubles it. With the Release knob at its default (about 400 ms) that is from about 50 ms to about 3.2 s. 0 counts as no lift (the knob), because REAPER writes 0 when a note has no lift. |

Pressure and CC74 are smoothed over about 5 ms, so steep curves do not click.

### Channel 1 for all notes

Channel 1 is the MPE manager channel. What you draw there works on every note at once, on top of each note's own curves:

| Channel 1 | What it does to all notes |
|---|---|
| **Pitch bend** | Bends them together by up to ±2 semitones, added to each note's own bend. |
| **Pressure** | Scales their loudness: 127 = full, 64 = about half, 0 = silent. Full until a pressure message on channel 1 arrives. |
| **CC74** | Added to the CC74 of each note, so all notes open together (Filter 1 on M). 0 until a CC74 on channel 1 arrives. |

At every play start, and after a jump, channel 1 goes back to bend 0, full pressure and CC74 0, until its curves send a new value.

### CC74 and Filter 1

To make CC74 work, set Filter 1 up for MPE:

1. Choose a **type** for Filter 1; **LP** is the clearest. With "-" (off) there is nothing to open.
2. Turn the **Cutoff** knob down until the sound is dull: that is where a note starts.
3. Right-click the small box next to Cutoff and choose **M**.
4. **Left-drag that box upwards** to set how far CC74 opens the filter. The ring must go clockwise from the knob's pointer; anticlockwise means CC74 closes the filter.

Filter 1 then runs once for every note, with its own type, Cutoff and Reso, and each note's CC74 moves its cutoff:

> cutoff of a note = the Cutoff knob (or the F1/M Freq automation at that moment) + the range × (CC74 of the note + CC74 of channel 1) / 127

| Situation | Result |
|---|---|
| A note without CC74, or with CC74 0 | Sits at the Cutoff knob |
| CC74 127 | Adds the full range; the cutoff cannot go above the knob's maximum, so keep the knob or its automation low enough to leave room |
| Pre-Gain | Still comes before the filter, now per note |
| The single Filter 1 after all notes | Skipped while M is chosen |
| Filter 2 | Stays one filter after all notes |
| M without MPE | Does nothing; Filter 1 works as usual |

### Working with CC74 in REAPER

| Task | How |
|---|---|
| Drawing CC74 in the piano roll | REAPER writes new CC points on the MIDI editor's current channel. Set the editor to the note's channel first (the channel menu at the bottom of the MIDI editor), or the curve lands on another channel and the note does not react. MPEcreator's CC74 button shows the lane. |
| An envelope and CC74 together | An automation envelope on **F1/M Freq** sets where all notes start, and can move over the whole piece; each note's CC74 opens that note above it. The Cutoff knob follows the envelope during playback, and the ring moves along. |
| All notes at once | Draw CC74 on channel 1 (see Channel 1 for all notes). |

### The amplitude envelope per note

With MPE on, Attack, Decay, Sustain and Release work for every note separately. Amaranth then sounds only while notes play or release, also when the envelope toggle is off. A released note keeps making grains during its release; Lift sets how long that release lasts.

### Good to know

- One note per channel, as in MPE: a second note on the same channel replaces the first.
- MPE mode is quieter than MPE off: velocity, pressure and Sustain all lower the level. Raise Post-Gain or Sustain when needed.
- Follow MIDI pitch still decides whether the note sets the pitch; the bend works in both cases.
- Filter 1 on M costs CPU per note: five sounding notes are five filters. The NL, 303 and Vowel types cost more than LP, BP and HP.
- The Seed works the same with MPE on: a note gives the same grains wherever it is.

## CPU

Amaranth is a JSFX and can be heavy. Lower the maximum number of grains, switch HQ off, or lower the Overlap (fewer grains at once) to save CPU.
