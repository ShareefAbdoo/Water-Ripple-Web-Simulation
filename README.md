# Water — WebGL2 Ripple Simulation

An interactive, real-time water surface that runs entirely in the browser. Click or
drag to make waves and watch them refract a tiled pool floor, reflect a procedural
sky, and throw light caustics — all on the GPU.

### ▶ [Live demo](https://shareefabdoo.github.io/Water-Ripple-Web-Simulation/)

One file, no dependencies, no build step — the whole app is a single
[`index.html`](index.html) with the GLSL shaders inlined.

> Requires **WebGL2** (Chrome, Firefox, Edge, or Safari 15+). On a browser without
> it, the page shows a clear message instead of a blank screen.

---

## Controls

| Input | Action |
|-------|--------|
| **Click / tap** | Splash. Amplitude grows with how long you hold (quick tap = small, 800ms+ hold = large). |
| **Click + drag** | Continuous ripples; bigger when you move faster. |
| `R` | **Rain** — random drops, 8/sec. |
| `O` | **Oil slick** — iridescent rainbow surface. |
| `W` (hold) | **Wormhole** — an inward-pulling ring that collapses, then resets. Release to stop. |
| `Space` | **Freeze** — pause the sim and switch to an ice palette. |
| `C` | **Chromatic aberration** — toggle per-channel color fringing (on by default). |

A live status panel (top-right) shows which modes are active.

---

## Run locally

Nothing to install or build. Either:

- **Double-click `index.html`** — it opens straight from disk and runs.
- Or serve the folder:
  ```bash
  python -m http.server 8000   # then visit http://localhost:8000
  ```

---

## How it works

The surface is a GPU height field updated every frame with the discrete wave
equation, ping-ponged between two floating-point framebuffers:

```
h_new = 2·h_curr − h_prev + c²·∇²h        (c = 0.5, CFL-stable)
```

Per frame:

1. **Wave step** — Laplacian propagation, velocity damping, and a gentle restoring
   force that keeps the field bounded under sustained input. Disturbances are
   injected directly as shader uniforms (no CPU texture uploads).
2. **Caustics** — a grid of points displaced by the surface's refraction, additively
   blended into a light map for the floor.
3. **Composite** — surface normals computed inline, then: a refracted tiled floor
   seen through a Beer-Lambert water volume (depth-based color absorption), a
   procedural sky reflection with a specular sun glint, Fresnel blending (calm water
   shows the floor, steep ripples reflect the sky), sharpened caustics, and a
   micro-ripple shimmer.

**Performance:** resolution is fixed at load (512×512 desktop, 256×256 on touch
devices). If early frames run slow, the caustic mesh auto-drops to 128×128. Render
targets use `RGBA32F` when available, falling back to `RGBA16F`.

---

## License

[MIT](LICENSE)
