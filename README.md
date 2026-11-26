# Drone Tuner

A sustained drone note for singing and violin practice — warm, layered and reverberant
rather than a bare beep. Installs on your phone as an app and works offline.

## Features
- 12 notes, octaves 1–5, A4 tuning from 415 to 446 Hz (remembered between visits)
- Four sounds: **Strings**, **Tanpura**, **Choir** and **Pure**
- Layers: low octave, root, pure 3:2 fifth, octave
- Room (reverb) and volume controls; Space bar toggles play on desktop

## How the sound is made
Each note is synthesised in the browser with Web Audio: custom overtone spectra, 2–4 detuned
voices per pitch spread across the stereo field with slow pitch drift, a resonant low-pass with
a slow sweep (plus vowel formants for Choir), gentle amplitude "breathing", and a generated
convolution reverb. It's rendered offline into a 10-second loop with a crossfaded seam and played
through a normal `<audio>` element, so it plays like media (and isn't muted by the iPhone silent
switch the way live Web Audio is).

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
