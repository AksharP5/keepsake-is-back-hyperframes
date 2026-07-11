# Keepsake Is Back — HyperFrames

<p align="center">
  <a href="./keepsake-is-back.mp4">
    <strong>▶ Watch the rendered video</strong>
  </a>
</p>

<video controls width="720" src="./keepsake-is-back.mp4"></video>

[Download / watch the MP4](./keepsake-is-back.mp4)

A standalone HyperFrames recreation of the Anthropic **Fable 5** announcement video, adapted to spell **KEEPSAKE**.

The composition recreates the pixel-art marquee, pig movement, bird animation, split-flap letter placement, per-letter hand motion, and synchronized placement sounds in native HTML/canvas HyperFrames.

## Included

- `index.html` — the complete HyperFrames composition.
- `assets/fableData.js` — sprite-grid data used by the composition.
- `assets/keepsake-audio-clicks-fixed.m4a` — the synchronized audio track, including a placement click for every KEEPSAKE letter.
- `keepsake-is-back.mp4` — the rendered result shown above.
- `package.json` — pinned HyperFrames CLI scripts.
- `hyperframes.json` — project configuration.

## Requirements

- Node.js 22+
- npm
- FFmpeg available on `PATH`
- A browser supported by the HyperFrames CLI

## Run it

```bash
npm install
npm run check
npm run preview
npm run render
```

The output from `npm run render` is `keepsake-is-back-hf-24fps.mp4`.

For the exact 316-frame delivery:

```bash
npm run render:exact
```

That produces `keepsake-is-back-hf-exact-hq.mp4` at 1080×1080, 24fps, 316 frames, and 13.166667 seconds.

## Composition notes

The reference animation has fewer letter-placement beats than KEEPSAKE. This version extends the original visual mechanism across all eight letters: the actual pig placement motion is replayed and positioned for each tile, rather than adding unrelated decorative effects. Audio is treated as part of the same event system, with a click aligned to every visible letter placement.

The composition uses a deterministic GSAP timeline and a canvas renderer so frame seeking and MP4 rendering stay stable.

The sprite/timing data and derived audio are adapted from the public [`pulkitxm/fable-is-back`](https://github.com/pulkitxm/fable-is-back) reference recreation; this repository focuses on the standalone HyperFrames implementation.
