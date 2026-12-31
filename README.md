# Bloom 2027 — Living Mobile Planner

A calm, living, offline-ready **2027 mobile planner** with an animated alpine sky backdrop that automatically adapts to your local time of day (`Morning`, `Day`, `Sunset`, `Night`), plus an optional **True Dark OLED** mode.

## Features

- **Automatic Time-of-Day Alpine Atmosphere (`#ambientCanvas`)**
  - **Morning / Day / Sunset:** breathing sun halo, drifting clouds, soaring distant birds, rising cabin chimney smoke, warm window glow, and swaying blossom petals.
  - **Night / OLED:** twinkling stars & occasional shooting stars, crescent moon halo, drifting aurora veil, flickering cabin hearth windows & path lanterns, chimney smoke, and floating fireflies.
  - Subtle pointer parallax & card shimmer, plus a visible **Pause / Play motion** toggle and `prefers-reduced-motion` support.
- **Growing Bloom Companion:** 5-stage animated SVG flower (`Seed` → `Sprout` → `Bud` → `Opening` → `Full radiant bloom`) driven by today's habit completion %.
- **Calm Sanctuary (Focus & Breathe):** breathing orb (`Box 4-4-4-4`, `Calm 4-7-8`), `5m / 15m / 25m` focus timer (`+30 pts`), and synthesized offline Web Audio soundscapes (`Rain`, `Wind`, `Crickets`).
- **Offline-Ready Trackers:** Today's habits (6 clean starter habits — no reading/journal clutter), Health (animated sloshing water glass, live Sleep dial, Steps, Workouts), Finances (shimmering Savings jar, budgets, no-spend days), Calendar (Today jump + mood dots), Goals (live progress sliders), Content pipeline, Vision Board (lightbox editor), Year in Dots, Monthly Reset, and Settings (JSON backup export/import + Auto scene switch).
- **Zero-Dependency Runtime:** inline SVG icons, Web Audio chimes, Android haptics, and particle bursts work cleanly offline.

## Install on Android

Download `app-debug-alive.apk` from the **Releases** tab and install it on Android.

> Note: If you previously installed an earlier debug-signed `Bloom 2027` build, uninstall it first if Android reports a signature mismatch.

## Run Locally

Open `index.html` directly in any modern browser, or serve this folder locally:

```bash
python3 -m http.server 8080
```
