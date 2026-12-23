# Resonance Garden — Generative Music & Living Painting

An interactive art-and-technology piece for **InnovArt 2027** (Devpost).

## What it does
Click "Plant a Sound" or tap the canvas. Each click:
1. Plays a note from a pentatonic scale (Web Audio API, synthesized live — no audio files).
2. Grows a recursive, branching "flower of light" on the canvas, whose hue is mapped from the pitch.

Sound becomes painting, and the painting keeps swaying after the sound fades — a small garden where music is remembered as light.

## How to run
Open `index.html` in any modern browser. No build step, no dependencies, no server required (double-click works).

## Tech
- Vanilla JavaScript, Web Audio API (oscillator synthesis), Canvas 2D (recursive fractal branching)
- Single file, ~3 KB

## Built with AI assistance
Created with the assistance of Muse (AI). The concept, selection, and submission are by the participant.

## License
MIT
