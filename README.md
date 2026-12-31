# Portfolio

Single-page portfolio site for Dan Rowe. Writer, content manager, marketer.

Live: https://www.danroweportfolio.co.uk

## Stack

One `index.html` file. All styles are inline. Tailwind loads from CDN. There is
no build step. Case studies open as modal overlays from the cards.

The look is dark: near-black ground, Playfair Display over Inter, a gold accent.
If you are adding to it, match what is there.

## Running it locally

```bash
npm install
node serve.mjs
```

Serves the project root at http://localhost:3000. Set `PORT` to use another
one, for example `PORT=3101 node serve.mjs`. Do not open `index.html` as a
`file://` URL, because the video and PDF embeds will not load.

To screenshot a page:

```bash
node screenshot.mjs http://localhost:3000 label
```

Output lands in `temporary screenshots/`, numbered so nothing gets overwritten.
`scratch/check.mjs` sweeps the site for 404s, console errors, broken images and
dead links. Run it before any push.

## Layout

```
index.html               the whole site
assets/<client>/         per-client media
scratch/                 one-off scripts, kept for reference
scratch/light-rebuild/   a light-theme rebuild from Nov 2026, parked, not in use
temporary screenshots/   screenshot output
```

Client folders: `bridgwater`, `purplex`, `starbubs`, `taunton`, `warwick`,
`growthtechnology`, `smc`.

Growth Technology and SpiderMite Control media comes from
`Desktop/GT Portfolio/Portfolio - Growth Tech`. `scratch/gt-assets.sh` is the
ffmpeg pass that resizes the originals into `assets/`. Re-run it from the
project root to refresh them.

## Assets

Two rules matter here.

**GitHub rejects any file over 100MB.** Video and PDF exports have to sit under
that or the push fails. `Behind the Nest.mp4` and the full `Art of Marketing.pdf`
both crossed it and are excluded, with a YouTube embed and a compressed
`-web.pdf` used in their place.

**Source masters stay out of git.** The `.mov` files are the originals and run
to roughly 3.7GB. They live on disk and are ignored. The `.mp4` exports are what
the site serves. Same idea for the source PNGs, where the site uses smaller
`-web.jpg` versions.

If you add a file to `assets/` and it does not appear on the live site, check
`.gitignore` first. That is what caused the missing webinar video poster.

## Deploying

Vercel watches `main` and deploys on push. There is no config file and no
manual step.
