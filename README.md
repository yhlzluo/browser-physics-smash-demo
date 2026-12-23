# Browser Physics Smash Demo

A zero-dependency, single-file HTML5 Canvas + procedural Web Audio API demo showcasing two tactile browser toys:

1. **Silicone Pop It** — 6x6 tactile dimple grid with pointer-swipe popping, radial spring bounce, and pitch-shifted Web Audio bubble pop synthesis.
2. **Spiderweb Mirror Shatter** — Procedural radial + concentric fracture network with screen shake, gravity-driven glass shards, and high-pass filtered noise burst SFX.

**[Live Interactive Demo (GitHub Pages)](https://yhlzluo.github.io/browser-physics-smash-demo/)**

## Why This Repo Exists

This minimalist demo extracts the core Canvas + Web Audio patterns used in **[VentNow](https://ventnow.top/)** — a free, zero-signup browser virtual rage room with **50 interactive physics smash & fidget toys** (HTML5 Canvas, Matter.js rigid bodies, WebGL Navier-Stokes fluid, and Kenney CC0 sound effects).

If you are comparing browser physics engines, bundle footprints, or mobile touch latency across 50 interactive Canvas/WebGL toys, see the full technical matrix:
- [50 Browser Rage Room Toys — Engine Specs & Comparison Table](https://ventnow.top/guides/50-browser-rage-room-toys-specs-and-comparison/)

## Architecture Highlights

- **Zero external libraries or audio files**: Entire demo lives in `index.html` (< 12 KB raw).
- **Retina-crisp scaling**: Automatically syncs `devicePixelRatio` (capped at `2x` for steady 60 FPS on mobile GPUs).
- **Pointer Events unified**: Mouse click/drag and mobile multi-touch swipes share one `pointerdown`/`pointermove` pipeline with `touch-action: none`.
- **Procedural Web Audio**: Synthesizes both bubble pop sine sweeps and high-pass filtered glass fracture transients on the fly without decoding MP3/OGG buffers.

## Run Locally

Just open `index.html` in any modern browser, or serve locally:

```bash
python -m http.server 8080
```

## Full 50-Toy Collection

Want to try the full set (jammed office printer smash, hydraulic press, watermelon rubber-band burst, bubble wrap, 3-round Rage Gauntlet, WebGL fluid paint, and 44 more)?
Visit **[ventnow.top](https://ventnow.top/)** (English & 中文, zero login).

## License

MIT + NO CLAUDE License (MITNC-1.0) — see [LICENSE](./LICENSE).
