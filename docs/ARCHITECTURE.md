# Architecture

`volume-shader-BM` is intentionally a single-file WebGL application (`index.html`).

## Rendering Pipeline
- Fullscreen triangle (`[-1,-1, 3,-1, -1,3]`) in vertex shader.
- Fragment shader dispatches `mapDE(vec3 p)` across three distance estimators:
  - `0`: **Mandelbulb** (trig-heavy, orbit trap coloring)
  - `1`: **Menger Sponge** (box-fold fractal, crisp geometry)
  - `2`: **Mandelbox** (sphere/box-fold fractal, deep cavities)
- Sphere tracing marches along the ray using `0.9 * DE` until `DE < eps` or step budget is exhausted.
- Finite-difference normals + directional diffuse + specular + step-count ambient occlusion.

## Benchmark Loop
- **Capped mode**: `requestAnimationFrame` (vsync to display refresh rate).
- **Uncapped mode**: `MessageChannel` loop with `gl.readPixels(0,0,1,1,...)` to wait for GPU completion.
- **10 s test**: 1 s discarded warmup → 10 s collection of frame deltas → Avg FPS, 1% Low FPS, normalized Score, and copyable text summary.
- **Sparkline**: 90-sample rolling frame-time `<canvas id="graph">` with a 16.67 ms (60 FPS) reference line.
