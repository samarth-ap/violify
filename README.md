<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/header-still.png">
    <img src="docs/header.gif" width="100%" alt="Pixel-art violin being bowed. Its strings stretch into a pitch chart where one stretch of the student's line turns red and is labelled sharp by 60 cents.">
  </picture>
</p>

**Violify is a practice coach for Carnatic violin.** Give it a teacher's recording and your own, and it tells you which swaras you played sharp or flat, when, and by how much.

`React` `TypeScript` `Vite` `Firebase` `Python` `librosa`

## What it finds

![Two pitch curves over time, with the stretch where the student plays sharp shaded red](docs/pitch-errors.png)

As a check, 15 seconds of the sample recording were copied and the stretch from 8.6 s to 10.1 s was bent sharp by 60 cents. The detector flagged that stretch and nothing else:

```
  8.7s –   9.2s  │  ↑ SHARP  │  +73 cents  │  swara: G3
  9.2s –   9.5s  │  ↑ SHARP  │  +62 cents  │  swara: G3
  9.6s –   9.8s  │  ↑ SHARP  │  +55 cents  │  swara: G2
  9.9s –  10.1s  │  ↑ SHARP  │  +60 cents  │  swara: M1
```

## How the comparison works

1. **Track the pitch.** `librosa.pyin` extracts the fundamental frequency of both recordings, from G3 to E6.
2. **Line them up.** Nobody plays at exactly their teacher's speed, so dynamic time warping on constant-Q features matches each moment of one recording to the other.
3. **Measure the gap.** The difference is taken in cents. Anything more than 30 cents off for at least 100 ms counts as a mistake.
4. **Name the swara.** Frequencies map to the twelve swarasthanas relative to Sa, currently fixed at E4.

## The app

![The practice screen, with line repetitions and a live swara detector](docs/practice.png)

- **Live swara detector.** Listens through your microphone, right in the browser, and names what you are playing.
- **Practice tools.** A repetition counter, a metronome and a shruti drone.
- **Lessons.** A library of lessons to practise from.

## Run it

The app, at `http://localhost:3000`:

```bash
npm install
npm run dev
```

Choose **Continue as Guest** to look around without an account. To use your own Firebase project, follow [FIRESTORE_SETUP.md](FIRESTORE_SETUP.md).

The analysis scripts:

```bash
cd dsp
pip install -r requirements.txt fastdtw
python scripts/06_pitch_errors.py /path/to/teacher.wav /path/to/student.wav
```

This prints the report and saves a plot and a CSV under `dsp/outputs/`.

| Script | What it does |
|---|---|
| `03_pitch_curve.py` | Plots one recording's pitch |
| `05_dtw_alignment.py` | Aligns two recordings |
| `06_pitch_errors.py` | Reports sharp and flat notes |
| `07_onset_errors.py` | Reports early and late notes |
| `live_swara_detector.py` | Names swaras from the microphone in a terminal |

## What's unfinished

- The Coach screen shows sample results. Connecting it to the Python analysis is the next big step.
- The accuracy meters during a practice session are placeholders too.
- Timing detection pairs notes by order, so one missed note throws off the ones after it.
- Sa is fixed at E4. It should follow the player's own tuning.
