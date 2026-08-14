# griii

**A topographic drum sequencer for monome arc.**

Four tracks of generative drum patterns for the [monome arc (2025 edition)](https://monome.org/docs/arc/) running **iii**, built on the drum map from Mutable Instruments **Grids**. The arc runs the whole instrument standalone — plug it into anything that speaks USB MIDI, turn knobs, and it plays. A global switch swaps the Grids engine for a Euclidean engine.

Pattern data and the topographic concept come from [Mutable Instruments Grids](https://github.com/pichenettes/eurorack) by Émilie Gillet, GPLv3. This script is likewise GPLv3.

---

## Requirements

- monome arc, 2025 edition, running the **iii** platform
- something to receive USB MIDI: a computer, or a USB MIDI host box connected to a drum machine / sampler / synth

## Install

1. Open `griii.lua` in the iii editor (see [monome's iii docs](https://monome.org/docs/iii/)) with the arc connected.
2. Run it. You should see a brief comet sweep across the rings, then the pattern view.
3. To make it the boot script, save it to the device as `init.lua` so it starts whenever the arc gets power.

**Recovery:** if a boot script ever misbehaves, hold the arc's key while the device restarts to skip `init.lua`.

## Quick start

1. Connect the arc to your MIDI host and route its MIDI to a drum sound source. By default the four tracks send **C1 / D1 / F#1 / C#1 on channel 10** — kick, snare, closed hat, and a second kick lane on a General MIDI kit — at 120 BPM.
2. The first page is **DENSITY**: each knob fills in or thins out its track's pattern. This is the main "play" control.
3. Short-click the key to reach **MAP**: knobs 1–2 move through the drum map — every position is a different groove. Knob 3 adds chaos, knob 4 sets BPM.
4. Hold the key down and turn knobs for **transport**: start/stop/reset, the drop crossfader, and scene morphing (details below).

## How it works

Grids mode reads a 5×5 map of drum patterns distilled from real electronic music. The **map X/Y** position blends the four nearest patterns into one, per instrument (BD / SD / HH). Each track's **density** acts as a threshold on that pattern: low density plays only the structural backbone, high density fills in ghost notes. **Chaos** perturbs the threshold randomly for organic variation — steps that only trigger because of the current chaos roll shimmer dimly on the ring, so you can watch the dice being rolled.

Euclidean mode instead distributes hits evenly around a per-track loop: **density** sets the hit count, **length** the loop size (1–32), so tracks can polymeter against each other.

Steps are 32nd notes, like the module: a 32-step pattern at rate 1/1 is one bar.

---

## Interface

Two contexts: **MAIN** (performance) and **CONFIG** (setup). All navigation is on the single key:

| Gesture | Action |
|---|---|
| **Short click** | Next page within the current context |
| **Double-click** | Switch MAIN ↔ CONFIG (also auto-saves everything) |
| **Hold** | Momentary ALT layer — transport on MAIN, extra functions elsewhere |

The rings flash on a context switch — brighter for MAIN, dimmer for CONFIG. Each context remembers which page you were on.

### MAIN pages

The page cycle depends on the global mode:

- **Grids mode:** DENSITY → MAP → ROTATE
- **Euclidean mode:** DENSITY → LENGTH → ROTATE

#### DENSITY (default)

Knobs 1–4 = per-track density. The ring *is* the readout: the pattern is drawn around all 64 LEDs (doubled in Grids mode, spread evenly in Euclidean), and how full it looks is the density. A full-bright playhead sweeps the ring; every trigger flashes the whole ring at the note's velocity. Faint dots every 8 steps mark the quarter notes.

#### MAP (Grids only)

| Knob | Function |
|---|---|
| 1 | Map X |
| 2 | Map Y |
| 3 | Chaos (0–255) |
| 4 | BPM (40–240) |

Pattern in the south half, knob values as fills in the north half. Moving X/Y reshapes the groove live.

#### LENGTH (Euclidean only)

Knobs 1–4 = per-track loop length (1–32). The north fill shows the length with a bright marker every 4 steps.

#### ROTATE

Knobs 1–4 rotate each track's pattern — endless in both directions. **Hold + turn a knob** to zero that track's rotation.

### Transport (hold the key on DENSITY / MAP / LENGTH)

Holding the key turns the knobs into transport controls; release returns to the page.

| Knob | Function |
|---|---|
| 1 | **Start / Stop / Reset** — stopped: turn CW to start. Playing: a ~quarter-turn CW fires a reset to step 1 (a gauge fills as you turn); turning CCW (with the gauge empty) stops |
| 2 | **Drop ↔ Fill** — see below |
| 3 | **Scene store** — turn CCW into the west wall to save scene **A**, CW into the east wall to save scene **B** (rings flash to confirm) |
| 4 | **Scene crossfader** — morph between A (west) and B (east) |

**Drop:** turning knob 2 CCW walks a five-stage breakdown, each track fading out smoothly (velocities sink before the track vanishes): percussion out → snare out (kick + hats) → hats out (just kick) → kick out (silence) → hats return (just hats). The ring shows the four track groups fading as blocks.

**Fill:** turning knob 2 CW from zero charges a progress bar across the north of the ring — nothing happens until the bar completes, then Fill snaps on: a global density boost that thickens every track into a fill. Back the knob off and it releases instantly.

**Scenes** capture the morphable state — map X/Y, chaos, BPM, humanize, swing, and each track's density / rotation / length. Dial in a groove, slam it into A; dial in another, slam it into B; then ride knob 4 between them. Scenes persist in the saved state.

### CONFIG pages

Double-click to enter CONFIG (double-click again to return — this also saves). Short-click cycles:

| Page | Knobs |
|---|---|
| **MODE** | Any knob: CW = Euclidean, CCW = Grids (global). Each ring previews its track in the selected mode |
| **INSTRUMENT** | Per-track voice: which drum-map layer (BD / SD / HH) drives the track. Three slots across the south; CW moves the marker clockwise. Give track 4 its own identity — by default it doubles the kick, but it can be a second snare or hat line with its own density/rotation/rate |
| **RATE** | Per-track clock rate: 1/4 · 1/3 · 1/2 · **1/1** · 2/1 · 3/1 · 4/1 · 6/1 · 8/1. Drawn as a fraction (numerator SW, denominator SE). 1/1 = 32nd-note steps, one-bar loop |
| **NOTE** | Per-track MIDI note. Knob = semitone (the 12-LED group at lower-left); **hold** + knob = octave (the 7-LED group at upper-west) |
| **CHANNEL** | Per-track MIDI channel 1–16 |
| **VELOCITY** | Per-track velocity range on a 7-o'clock→5-o'clock gauge. Knob = **max**; **hold** + knob = **min**. In Grids mode the pattern's level maps continuously across this range; in Euclidean mode downbeats hit max, other steps min |
| **FEEL** | 1 = Humanize (0–100%, random timing jitter) · 2 = Swing (0–75%) · 3 = Chaos (0–255) · 4 = BPM (40–240) |

---

## MIDI

**Out** (while on internal clock):

| What | Detail |
|---|---|
| Notes | Note-on with continuous velocity per track (note/channel per CONFIG), note-off before the next step |
| Clock | 0xF8 at 24 ppqn while the transport runs |
| Start (0xFA) | When the reset gesture fires — slaved gear restarts from the top |
| Continue (0xFB) | Transport start |
| Stop (0xFC) | Transport stop |

**In:** incoming MIDI clock (0xF8) slaves griii to the external tempo — 96 ticks per bar, the BPM knob is ignored while slaved. Start resets to step 1 and plays; Stop pauses; Continue resumes. After ~2 s without clock it falls back to the internal clock.

## Saving

Everything (all track and global settings, plus both scenes) auto-saves when you double-click between contexts, and loads at boot.

---

## Credits

- Pattern data and the Grids concept: [Mutable Instruments Grids](https://github.com/pichenettes/eurorack), © Émilie Gillet, GPLv3
- [monome](https://monome.org) arc + iii platform

## License

[GPLv3](LICENSE) — as a derivative of the Grids firmware data, this script carries the same license.
