# Pulse Web — Metronome, Tuner & Fretboard

A responsive, zero-dependency **HTML + CSS + JavaScript** web port of the **Pulse** Android app.

## Live App
Access **Pulse Web** directly from any phone, tablet, or desktop browser via GitHub Pages (HTTPS enabled):

- **URL:** [https://rodolfoluppi.github.io/pulse-metronome-web/](https://rodolfoluppi.github.io/pulse-metronome-web/)
- Because it runs over HTTPS, all three tabs — including the **microphone Tuner (`A4 = 440 Hz`)** — work out of the box when you allow microphone access.
- On mobile, you can also use your browser's **Add to Home Screen** option for quick app-like access.

## Features
- **Metronome** — Big rotary tempo dial (`30–260 BPM`), Web Audio lookahead scheduler, 5 synthesized sound kits (`Woodblock`, `Click`, `Beep`, `Rimshot`, `Cowbell`), tappable beat accent LEDs, time signatures (presets + custom), tap tempo, subdivisions, volume/mute controls, wake lock support, and `Space` shortcut on desktop.
- **Chromatic Tuner (`A4 = 440 Hz`)** — On-device YIN pitch detection via Web Audio (`getUserMedia`), arc needle gauge (`-50` to `+50` cents), `♭ FLAT` / `SHARP ♯` directional indicators, and color-coded note display (**red** when out of tune, **green** when tuned).
- **24-Fret White Guitar Fretboard** — Complete 24-fret neck with 12 frets visible at a time, smooth vertical scrolling, pinned string-tuning header, 8 scales with amber-highlighted root notes, 8 tuning presets + custom per-string steppers, and synthesized scale playback preview.
- **Responsive Design** — Adapts cleanly from mobile (bottom tab bar, compact layout) to desktop (top navigation bar, two-column studio layouts).

## Usage
Open `index.html` directly in any browser for the **Metronome** and **Fretboard**. For **microphone access in the Tuner**, serve it over `localhost` or **HTTPS** (for example, via GitHub Pages):

```bash
python3 -m http.server 8080
```
