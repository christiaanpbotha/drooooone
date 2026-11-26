# Drone Tuner

A sustained drone note for singing and violin practice — warm, layered and reverberant
rather than a bare beep. Installs on your phone as an app and works offline.

## Features
- 12 notes, octaves 1–5, A4 tuning from 415 to 446 Hz (remembered between visits)
- 26 instruments in five families, all level-matched:
  - **Strings:** string section, violins, cello, double bass, hurdy-gurdy
  - **Drones:** tanpura, shruti box, harmonium, accordion, bagpipe drone, didgeridoo
  - **Winds:** flute, clarinet, oboe, bassoon, French horn, brass
  - **Voices:** choir "aah", "ooh" and "eeh", hum
  - **Keys & pure:** pure tone, sine, pipe organ, warm pad, singing bowl
- 16 intervals to layer over the root (low octave and low fifth, every interval from minor 2nd to major 7th, octave, 12th), each labelled with the note it produces
- Chord presets: Root, Power, Major, Minor, Sus4, Dom 7, Tanpura (Pa–Sa–Sa'), Open 5ths
- Interval tuning: **Just** (pure ratios like 3:2 and 5:4, beatless, ideal for ear training) or **Equal** (matches a piano)
- Room (reverb) and volume controls; Space bar toggles play on desktop

## How the sound is made
Each note is synthesised live in the browser with Web Audio: custom overtone spectra, 2–3 detuned
voices per pitch spread across the stereo field with slow drift, a low-pass filter
(plus vowel formants for Choir), gentle "breathing", and a light reverb built from delay taps with no feedback (so it can never ring or whistle). Because it's
live, note and tuning changes are instant, and it's kept light: a handful of oscillators, and the
no waveform drawing, so it runs smoothly on phones.

## Put it online with GitHub Pages
1. Create a new repository (e.g. `drooooone`) and upload all files in this folder to it.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
3. After a minute it's live at `https://<your-username>.github.io/drooooone/`.

## Install on your phone
- **Android (Chrome):** open the link → ⋮ menu → **Add to Home screen / Install app**.
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.

## Updating
After changing files, bump `CACHE` in `sw.js` (e.g. `drone-tuner-v2`) so installed copies pick up the new version.
