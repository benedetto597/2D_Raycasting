# 2D Raycasting

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![p5.js](https://img.shields.io/badge/p5.js-1.4.1-ED225D?logo=p5dotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Interactive 2D visibility and shadow-casting visualization built with vanilla JavaScript and p5.js. Two omnidirectional light emitters cast 360 rays each across randomly generated line-segment barriers, computing exact closest-hit intersections in real time with zero build tools or external dependencies beyond the bundled p5.js library.

> Archived: superseded by [Rendering_Raycasting](https://github.com/benedetto597/Rendering_Raycasting) (live demo: [rendering-raycasting.vercel.app](https://rendering-raycasting.vercel.app)).

![2D Raycasting visualization showing two ray emitters illuminating randomly placed walls on a black canvas](docs/assets/screenshot.png)

## Overview

In top-down 2D games and simulations, determining which regions of a map are visible from a point—for line-of-sight checks or 2D torch lighting—reduces to testing rays against surrounding wall segments.

This sketch implements that visibility pipeline from scratch on a `400 × 400` p5.js canvas:

- **Boundaries** (`Boundary`) are finite 2D line segments defined by two endpoints.
- **Rays** (`Ray`) start at a particle's position and extend infinitely along a unit direction vector.
- **Intersections** (`Ray.cast`) use the parametric [line–line intersection](https://en.wikipedia.org/wiki/Line%E2%80%93line_intersection) determinant formula with `0 < t < 1` (constraining the hit to the finite wall segment) and `u > 0` (constraining the hit to the forward direction of the ray).

Inspired by Red Blob Games' [2D Visibility](https://www.redblobgames.com/articles/visibility/) article and The Coding Train's [2D Raycasting](https://www.youtube.com/watch?v=TOEi6T2mtHo) coding challenge.

## Features

- **Dual 360° ray emitters:** Two `Particle` instances simultaneously cast 360 rays each (1° angular resolution) every frame.
- **Autonomous and interactive control:** `particle1` drifts smoothly across the canvas via 1D Perlin noise (`noise(xoff)`, `noise(yoff)`), while `particle2` tracks the mouse cursor (`mouseX`, `mouseY`).
- **Closest-wall occlusion:** For each ray, `Particle.look` evaluates intersections against every boundary and draws only the segment to the nearest hit point, producing crisp 2D shadows behind walls.
- **Procedural obstacle scene:** `setup()` generates 9 random interior line-segment walls plus 4 outer canvas border walls so rays always terminate within the viewport.
- **Self-contained browser run:** Bundles p5.js v1.4.1 locally under `pkg/`—no package manager, bundler, or internet connection required.

## Architecture

Each frame of the p5.js `draw()` loop updates both emitters, sweeps every ray against all boundaries to find the shortest intersection distance, and renders the resulting visibility lines:

```mermaid
flowchart LR
    subgraph SETUP["setup()"]
        CANVAS["Create 400x400 canvas"] --> WALLS["Generate 9 random walls<br/>and 4 canvas borders"]
        WALLS --> INIT["Create particle1 and particle2<br/>(360 rays each, 1 deg step)"]
    end

    subgraph DRAW["draw() frame loop"]
        CLEAR["Clear canvas<br/>and draw walls"] --> MOVE["Update particle positions<br/>particle1: Perlin noise<br/>particle2: mouse cursor"]
        MOVE --> SWEEP["Iterate 360 rays<br/>per particle"]
        SWEEP --> CAST["Ray.cast(boundary)<br/>Line-segment intersection<br/>(t in 0..1, u positive)"]
        CAST --> CLOSEST{"Nearest hit across<br/>all boundaries?"}
        CLOSEST -->|Yes| RENDER["Draw translucent ray<br/>to closest hit point"]
        CLOSEST -->|No| DROP["Skip ray"]
    end

    INIT --> CLEAR
    RENDER --> CLEAR
```

| File | Symbol | Responsibility |
|---|---|---|
| `src/scketch.js` | `setup()`, `draw()` | Initializes the `400 × 400` canvas, spawns 9 random interior boundaries plus 4 border walls, and drives both particles per frame. |
| `src/particle.js` | `Particle` | Holds a shared position vector and 360 `Ray` instances; `update()` moves the emitter in place, `show()` draws the emitter dot and ray stubs, and `look(walls)` resolves and draws the nearest hit per ray. |
| `src/ray.js` | `Ray` | Stores a reference to the emitter position and a unit direction vector; `cast(boundary)` solves the parametric line–segment intersection and returns a `p5.Vector` hit point when valid. |
| `src/boundary.js` | `Boundary` | Represents a wall segment between two `p5.Vector` endpoints (`a`, `b`) and renders it as a white line. |

## Tech stack

| Layer | Technology |
|---|---|
| Rendering & math | [p5.js](https://p5js.org/) v1.4.1 (`createCanvas`, `p5.Vector`, `noise`) |
| Logic | Vanilla JavaScript (ES6 classes) |
| Host page | HTML5 |

## Getting started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Edge, Safari).
- Optional: Python 3 or any static HTTP server if you prefer serving over `http://` instead of `file://`.

### Run locally

Clone the repository and open `index.html` directly in your browser:

```bash
git clone https://github.com/benedetto597/2D_Raycasting.git
cd 2D_Raycasting
```

Option 1 — open directly:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows (PowerShell)
start index.html
```

Option 2 — serve with Python's built-in HTTP server:

```bash
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

Move your mouse over the canvas to steer the second light source while the first moves autonomously. Refresh the page to generate a new random set of walls.

## Project structure

```text
2D_Raycasting/
├── index.html          # Entry page loading p5.js and sketch scripts
├── pkg/
│   ├── p5.js           # Bundled p5.js v1.4.1 (loaded by index.html)
│   └── p5.min.js       # Minified p5.js v1.4.1 bundle
├── src/
│   ├── scketch.js      # p5.js setup() and draw() loop, scene and particles
│   ├── particle.js     # 360-ray emitter and nearest-intersection lookup
│   ├── ray.js          # Ray geometry and parametric line-segment cast()
│   └── boundary.js     # Line-segment wall obstacle class
├── docs/
│   └── assets/
│       └── screenshot.png  # Rendered canvas capture
└── LICENSE             # MIT License
```

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
