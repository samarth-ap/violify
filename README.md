<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/header-still.png">
    <img src="docs/header.gif" width="100%" alt="Pixel-art violin being bowed. Its strings stretch into a pitch chart where one stretch of the student's line turns red and is labelled sharp by 60 cents.">
  </picture>
</p>

Violify helps you practice Carnatic violin. You give it a recording of your teacher and a recording of yourself playing the same thing, and it shows you where you went sharp or flat and by how much.

Built with React, TypeScript, Firebase and Python (librosa for the audio).

## Why I made this

When I was first learning Carnatic violin, it was hard to spot my own mistakes when my teacher wasn't watching. There's a quote I love: "Practice doesn't make perfect. Perfect practice makes perfect." I want to help Carnatic violin students around the world get more out of their practice and become better players.

## What it looks like

![Two pitch curves over time, with the stretch where the student plays sharp shaded red](docs/pitch-errors.png)

Here's a test on 15 seconds of a recording. The "student" is a copy of it with about a second and a half bent sharp by 60 cents. It caught that part and left the rest alone:

```
  8.7s –   9.2s  │  ↑ SHARP  │  +73 cents  │  swara: G3
  9.2s –   9.5s  │  ↑ SHARP  │  +62 cents  │  swara: G3
  9.6s –   9.8s  │  ↑ SHARP  │  +55 cents  │  swara: G2
  9.9s –  10.1s  │  ↑ SHARP  │  +60 cents  │  swara: M1
```

## How it works

First it tracks the pitch of both recordings with `librosa.pyin`. You're never going to play at exactly the same speed as your teacher, so it then uses dynamic time warping to match up the two recordings before comparing them.

After that it's just measuring the difference in cents. If you're more than 30 cents off for at least a tenth of a second, it counts as a mistake and tells you which swara it was. Right now it assumes Sa is E4.

## The app

![The practice screen, with line repetitions and a live swara detector](docs/practice.png)

There's a live swara detector that listens through your mic and shows what you're playing. The app also has a repetition counter, a metronome, a shruti drone and a lesson library.

## Running it

For the app:

```bash
npm install
npm run dev
```

Then open `http://localhost:3000` and hit **Continue as Guest** if you don't want to make an account. If you want to use your own Firebase project, the steps are in [FIRESTORE_SETUP.md](FIRESTORE_SETUP.md).

For the pitch comparison:

```bash
cd dsp
pip install -r requirements.txt fastdtw
python scripts/06_pitch_errors.py /path/to/teacher.wav /path/to/student.wav
```

It prints the mistakes and saves a plot and a CSV in `dsp/outputs/`. There are a few other scripts in there too:

| Script | What it does |
|---|---|
| `03_pitch_curve.py` | Plots one recording's pitch |
| `05_dtw_alignment.py` | Aligns two recordings |
| `06_pitch_errors.py` | Reports sharp and flat notes |
| `07_onset_errors.py` | Reports early and late notes |
| `live_swara_detector.py` | Names swaras from the microphone in a terminal |

## Still working on

- Hooking the Coach screen up to the Python code. It only shows sample results right now, and so do the accuracy meters in a practice session.
- Timing mistakes. If you miss one note, every note after it gets matched to the wrong one.
- Letting you set your own Sa instead of always using E4.
