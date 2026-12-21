# Notch

Single-page PWA for tinnitus notch sound therapy. Vanilla HTML/CSS/JS, no dependencies, no build step.

## Layout

- `index.html`: the entire app (inline `<style>` and `<script>`). Compact, minified-style code; match the existing terse style.
- `sw.js`: service worker, cache name `notch-v1`, network first with cache fallback. The precache list `F` must include every asset the app needs.
- `manifest.webmanifest`, `icon-*.png`: PWA metadata.
- `notch-app.zip`: packaged copy of `index.html`, `sw.js`, `manifest.webmanifest` and the icons. Regenerate it after changing any of them (`zip notch-app.zip index.html sw.js manifest.webmanifest icon-*.png`); don't edit it by hand.

## Running and testing

- Serve statically: `python3 -m http.server 8000`, open http://localhost:8000. No test suite or linter.
- Audio needs a user gesture and headphones to judge properly; verify audio changes in a real browser (and iOS Safari for background playback behaviour) rather than assuming.

## How the audio works

- Tone: `OscillatorNode` -> gain -> stereo panner. Gain is `(slider/100)^2 * max` (tone max 0.25, noise/music max 0.8) for a perceptually gentle volume curve.
- Notch: `chain()` builds an 8th-order Butterworth low-pass at `f/√2` and high-pass at `f*√2` (one-octave gap), applied in parallel. Web Audio biquad `Q` is in dB, hence `20*log10(q)`.
- Playback: the sound is rendered offline (`OfflineAudioContext`) into a WAV blob and played via the `<audio>` element, because phones keep that running in the background more reliably than live Web Audio. Changes to frequency, volume, notch or source call `rebuild()`, which re-renders.
- Noise loops get the first 2 s trimmed to drop filter start-up transients.

## Storage

`localStorage` keys: `notch.f` (pitch), `notch.m` (up to 3 saved matches), `notch.r` (weekly ratings), `notch.t` (seconds listened per day). Keep these stable so existing users' data survives updates.

## Conventions

- Safety first: the disclaimer text and conservative default volumes are deliberate. Do not raise default or maximum gains, or remove the disclaimer.
- Keep it dependency-free and fully offline-capable. Bump the cache name in `sw.js` when shipped assets change so clients refresh.
- Respect light/dark via the CSS variables in `:root`; keep touch targets at least 44px.
