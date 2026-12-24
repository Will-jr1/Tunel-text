# WebGL Text Tunnel

A standalone, zero-build **Three.js + GLSL** kinetic typography tunnel effect featuring a hyperbolic-flared elliptical mesh, 9-tap radial spectral chromatic dispersion, ACES Filmic `UnrealBloomPass`, and real-time interactive controls.

![WebGL Text Tunnel Preview](./assets/preview.png)

## Features

- **Single-file, zero-build architecture** — opens directly in any modern browser or deploys straight to GitHub Pages.
- **Custom GLSL Tunnel Shader** — high-density (`96 × 200`) parametric elliptical tunnel with smooth hyperbolic corner flare and optical depth falloff.
- **High-DPI Dynamic Typography** — renders multi-line text to a 2048px offscreen canvas with up to `16×` anisotropic filtering and seamless `RepeatWrapping`.
- **Optical Post-Processing Pipeline**:
  - 9-tap radial **Spectral Chromatic Aberration** (cool cyan/blue inner fringes, warm amber/red outer fringes).
  - **`UnrealBloomPass`** with dynamic luminance threshold and ACES Filmic tone mapping.
  - Subtle vignette + 1-LSB dithering to eliminate dark gradient banding.
- **Interactive Inspector UI** — collapsible floating panel with all 11 live parameters:
  - `Text Input`, `Font`, `Text Color`, `Background`, `Gap`, `Animation Speed`, `Stretch X`, `Stretch Y`, `Falloff`, `Bloom`, and `Chromatic`.
- **Motion & Accessibility** — damped pointer parallax, `Space` to play/pause, `prefers-reduced-motion` support, and clean GPU resource disposal on teardown.

## Running Locally

Because ES module importmaps and web fonts load cleanest over HTTP, serve the folder with any static server:

```bash
npx serve .
```

Or using Python:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Query Parameters

| Parameter | Example | Description |
|---|---|---|
| `?clean=1` | `/?clean=1` | Hides the floating Controls button for clean embeds/demos |
| `?t=<seconds>` | `/?t=0` | Freezes the tunnel at an exact deterministic timestamp (for screenshots/renders) |

## Keyboard Shortcuts

- **`Space`** — Pause / resume tunnel scrolling

## Deploy to GitHub Pages

No build step is required:

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.

## Tech Stack

- [Three.js](https://threejs.org/) (`0.160.0` via ES Module importmap)
- Custom GLSL Vertex & Fragment Shaders
- `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `ShaderPass`
- Google Fonts (`Instrument Serif`, `Playfair Display`, `Cormorant Garamond`, `Syne`, `Space Grotesk`, `Inter`)

## License

[MIT](./LICENSE)
