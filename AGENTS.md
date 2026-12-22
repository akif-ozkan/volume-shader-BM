# AGENTS.md

Guidelines for AI coding agents working on **Volume Shader Test** (`volume-shader-BM`).

## Core Philosophy
- **Single-file, zero-dependency**: All HTML, CSS, GLSL, i18n, and JS live inside `index.html`.
- **No build step**: Must run directly via `file://` or GitHub Pages.
- **Keep it fast & fair**: Benchmark changes must preserve comparable resolution presets (`720p`–`4K`), 1 s warmup, 1% low FPS, and clean GPU sync.
- **Large media**: Never commit raw `.mp4`/`.mov` files into git (already ignored in `.gitignore`).

## Structure
- `index.html` — full app, shader engine, UI, and 60+ language table.
- `privacy.html` — static zero-tracking privacy notice.
- `manifest.json` — PWA metadata.
- `docs/` — architecture, roadmap, and launch video recording guide.
