# Volume Shader Test

A **zero-dependency, single-file WebGL GPU benchmark** that renders a rotating 3D Mandelbulb fractal using distance-estimator sphere tracing. Open [`index.html`](index.html) in any browser and benchmark your GPU in 10 seconds — no build step, no frameworks, no tracking.

## Features

- **Single HTML file** — zero dependencies, instant startup, works offline.
- **Distance-estimator sphere tracing** — faster and sharper than fixed-step raymarching, with orbit-trap coloring and soft ambient occlusion.
- **Comparable benchmarks** — fixed resolution presets (`Auto`, `720p`, `1080p`, `1440p`, `4K`) so scores can be compared across machines.
- **Real GPU metrics** — 1 s warmup + 10 s run reporting **Average FPS**, **1% Low FPS**, normalized **Score**, and a live **frame-time sparkline** with a 60 FPS reference line.
- **Uncapped mode** — bypasses `requestAnimationFrame` vsync using `MessageChannel` + GPU sync so high-end GPUs aren't capped to monitor refresh rate.
- **GPU detection** — displays your renderer string via `WEBGL_debug_renderer_info` when available.
- **One-click Copy Result** — share your score cleanly on Hacker News, Reddit, X, or GitHub Issues.
- **60+ languages** — built-in translations with RTL support (`ar`, `he`, `fa`, `ur`) and saved preference.
- **Interactive controls** — drag to orbit, scroll to zoom, tweak resolution/steps/iterations, pause, or hide the panel.

## Usage

1. Download or clone this repository.
2. Open `index.html` in a modern browser (or enable **GitHub Pages** on `main` to share a live link).
3. Pick a resolution preset (`1080p` recommended for comparison) and click **10 s test**.
4. Click **Copy result** to share your score.

## Score Formula

```text
score = round(avgFPS * (width * height / 1e6) * (steps / 100) * (iterations / 6) * 100)
```

## Roadmap

- [x] Additional stress scenes (Menger Sponge, Mandelbox)
- [ ] Volumetric Clouds scene
- [ ] WebGPU backend with automatic WebGL2 / WebGL fallback
- [ ] Community GPU leaderboard via JSON PRs
- [ ] Shareable PNG score card

## License

[MIT](LICENSE)
