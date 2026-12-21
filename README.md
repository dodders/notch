# Notch

Play music with frequencies removed: a small offline-capable web app for tinnitus notch sound therapy.

You match a tone to your tinnitus pitch, then listen to noise or your own music with a one-octave gap ("notch") filtered out around that pitch.

> Experimental. Evidence for notch therapy is mixed and this is not a medical device. Keep the volume at or below your tinnitus, and stop if it gets worse. One-sided, pulsing or sudden-onset tinnitus needs a doctor.

## Features

1. **Match your pitch**: a log-scale tone slider (250 Hz to 16 kHz), fine steps, octave up/down checks, left/right/both ears. Save three matches and the median is used.
2. **Listen**: pink or white noise, or your own audio files, with the notch on or off. Sound is filtered offline into a WAV, then played through an `<audio>` element so phones keep it running in the background.
3. **Track it**: daily listening time and weekly loudness/bother ratings (0 to 10).

All data (pitch, matches, ratings, listening time) is stored in `localStorage` on the device. Nothing is uploaded; your music files never leave the browser.

## Running

It is a static site with no build step. Serve the folder over HTTP (service workers need `localhost` or HTTPS):

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. On a phone, use "Add to Home Screen" to install it as a PWA.

## Deploying to Cloudflare Pages

The app is static, so there is nothing to build. HTTPS (which Pages provides) is required for the service worker and "Add to Home Screen".

### Option 1: Git integration (recommended)

1. Push this repo to GitHub (`dodders/notch`).
2. In the Cloudflare dashboard go to **Workers & Pages** > **Create** > **Pages** > **Connect to Git** and pick the repo.
3. Use these build settings:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: leave empty
   - Build output directory: `/` (the repo root)
4. Save and deploy. Every push to `main` redeploys; other branches get preview URLs.

### Option 2: Direct upload with Wrangler

```sh
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name notch
```

`.` deploys the whole folder, including `notch-app.zip`, `README.md` and `CLAUDE.md`. To publish only the app files, copy them into a `dist/` folder and deploy that instead.

### Option 3: Dashboard upload

Create a Pages project with **Upload assets** and drag in the contents of `notch-app.zip` (unzipped).

### After deploying

- Open the `*.pages.dev` URL on your phone and use "Add to Home Screen".
- When you ship changes to cached assets, bump the cache name (`notch-v1`) in `sw.js` so installed copies refresh.
- Custom domains can be added under the project's **Custom domains** tab.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, CSS and JS |
| `sw.js` | Service worker: network first, falls back to cache for offline use |
| `manifest.webmanifest` | PWA manifest |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | App icons |
| `notch-app.zip` | Packaged copy of the above for upload/deploy |

## License

See [LICENSE](LICENSE).
