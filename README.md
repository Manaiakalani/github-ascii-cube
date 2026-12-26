<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <img src="docs/assets/logo.svg" alt="GitHub ASCII Cube logo" width="96" />
  </picture>
  <h1>GitHub ASCII Cube</h1>
  <p><strong>A rotating Three.js cube textured with the GitHub Mona logo, drawn as live ASCII by a GLSL post-process shader.</strong></p>
  <p>
    <a href="https://manaiakalani.github.io/github-ascii-cube/"><img src="https://img.shields.io/badge/demo-GitHub_Pages-181717" alt="Live demo" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" /></a>
  </p>
  <p>
    <a href="https://manaiakalani.github.io/github-ascii-cube/">Live demo</a> &middot;
    <a href="#run-it">Run it</a> &middot;
    <a href="#controls">Controls</a> &middot;
    <a href="#how-it-is-drawn">How it is drawn</a> &middot;
    <a href="#project-structure">Project structure</a> &middot;
    <a href="#testing-and-deployment">Testing and deployment</a>
  </p>
  <img src="docs/screenshot.png" alt="ASCII cube textured with the GitHub Mona logo, with Pause and Color controls" width="800" />
</div>

[Live demo](https://manaiakalani.github.io/github-ascii-cube/)

A rotating cube textured with the GitHub Mona logo, drawn as ASCII by a GLSL post-process shader. It recreates the cube in the [GitHub Shop](https://thegithubshop.com) footer: Mona on a box, rendered with the character ramp of two spaces, `.`, `<`, `>`, `#`.

Three.js r170 loads from jsDelivr. The page is `index.html`. [`about.html`](https://manaiakalani.github.io/github-ascii-cube/about.html) is a short write-up of the same pipeline.

## Run it

Serve the folder, then open the page. The script is an ES module, and the Mona texture and Three.js both come from the network.

```bash
python3 -m http.server 8080
```

Open http://localhost:8080.

Docker publishes the same files:

```bash
docker compose up
```

nginx listens on port 80 inside the container and Compose maps that to http://localhost:8080.

## Controls

The scene canvas is focused on load.

| Input | Action |
| --- | --- |
| Left / Right | Rotate around Y, and set the auto-spin direction |
| Up / Down | Rotate around X |
| Drag | Free rotation. Pointer events cover mouse and touch |
| Pause | Stop or resume the render loop |
| Color | Fade a rotating gradient in or out over 500ms |

Pause stops drawing, so drag and arrow keys show up again after Play. Arrow keys need the canvas focused.

## Features

- **Live ASCII post-processing**: a `RenderPass` + `ShaderPass` pipeline snaps the frame to a character grid, converts luminance to glyphs, and sharpens them with a Laplacian kernel.
- **Responsive character grid**: cell size adapts to viewport width (4px, 5px, 6px, or 9px) and device pixel ratio is capped at 2; resize is debounced by 100ms and disposes the old glyph atlas.
- **Smooth motion**: quaternion slerp with damping `0.25`, auto-spin at `0.0025` radians per frame, and a 2.2-second scale-in entrance.
- **Pointer + keyboard controls**: unified pointer events for mouse/touch drag, arrow-key rotation, a Pause/Play button, and a Color/Mono toggle.
- **Resilient texture loading**: uses the GitHub Shop Mona image when reachable; if the request is blocked, it paints an Invertocat onto a canvas and uses that instead.
- **Tab-hidden pause**: the render loop stops while the tab is hidden.
- **About page**: `about.html` documents the same pipeline in prose.

## How it is drawn

Three.js draws a `BoxGeometry(50, 50, 50, 32, 32, 32)` with a `MeshStandardMaterial`. The texture is the GitHub Shop Mona image. If that request is blocked, the page paints an Invertocat onto a canvas and uses that instead.

`EffectComposer` runs a `RenderPass`, then a `ShaderPass`. The fragment shader:

1. Snaps the frame to a cell grid.
2. Converts each cell to greyscale with ITU-R BT.709 weights (`0.2126`, `0.7152`, `0.0722`), then inverts it.
3. Picks one of the six characters from a canvas atlas.
4. Sharpens the glyph with a 5-tap Laplacian (`5 * center - neighbors`) and `smoothstep`.

Cell size follows the viewport width: 4px below 480, 5px below 768, 6px below 1024, and 9px from 1024 up. Device pixel ratio is capped at 2. Resize is debounced by 100ms and the previous atlas texture is disposed.

Rotation is a quaternion slerp toward a target, with damping `0.25`. An auto-spin of `0.0025` radians per frame keeps turning the target until you pause. The loop also pauses while the tab is hidden. The entrance scales the cube in over 2.2 seconds.

## Project structure

```
.
├── index.html            # Scene, GLSL shaders, glyph atlas, controls, render loop
├── about.html            # Short write-up of the pipeline
├── robots.txt            # Points crawlers at the sitemap
├── sitemap.xml           # Lists the two pages on GitHub Pages
├── Dockerfile            # nginx:alpine image serving the site
├── docker-compose.yml    # Maps host port 8080 to container port 80
├── docs/assets/          # README logos and screenshot
├── .github/workflows/
│   └── pages.yml         # Publishes index.html + about.html to GitHub Pages
├── LICENSE               # MIT
└── README.md
```

### Dependencies at runtime

- **Three.js 0.170.0** via jsDelivr import map (`three` and `three/addons/`).
- **Mona texture** fetched from `thegithubshop.com`; the Invertocat canvas fallback handles a blocked/CORS-failed request.
- **No build step or package manager**: both HTML files are self-contained and loaded directly by the browser.

## Testing and deployment

There is no automated test suite or lint script. [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publishes `index.html` and `about.html` to GitHub Pages on every push to `master` and on manual `workflow_dispatch`. The live site is https://manaiakalani.github.io/github-ascii-cube/.

To verify changes locally, serve the folder and check: arrow keys rotate and change auto-spin direction, drag works with mouse and touch, Pause stops the loop and Play resumes it, Color fades the gradient in/out, resizing rebuilds the glyph grid cleanly, and the fallback Invertocat appears if the Mona image is blocked.

## Troubleshooting and limitations

- **Blank page when double-clicking `index.html`**: the page uses ES modules and an import map; browsers need it served over HTTP(S). Use `python3 -m http.server 8080` or Docker.
- **Blank page offline or behind a strict CSP**: Three.js is loaded from jsDelivr. Without network access to that CDN, the scene cannot start. If the Mona image alone is blocked, the Invertocat fallback still renders.
- **Arrow keys do nothing**: the canvas must have keyboard focus; click it once or reload (the page focuses it on load).
- **Drag does not work**: Pause stops the render loop, so the frame only updates again after Play. On touch, the canvas uses `touch-action: none` and pointer capture for drags.
- **Docker port**: nginx listens on 80 inside the container; Compose maps it to 8080 on the host.
- **No reduced-motion branch**: the page animates continuously (auto-spin and entrance) until paused; use the Pause button to stop it.
- **GitHub Pages branch**: the workflow triggers on `master`, not `main`.

## Contributing

Issues and pull requests are welcome. The site has no build step, so most fixes are one-file changes — see "Testing and deployment" for local verification.

## License

[MIT](LICENSE)

Built by [@Manaiakalani](https://github.com/Manaiakalani).
