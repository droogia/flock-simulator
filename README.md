# Flock Simulator (2D)

Play live at  https://droogia.github.io/flock-simulator/

A boids flocking simulator in a single HTML file: HTML5 canvas and vanilla JavaScript, no dependencies, no build step. Open `flock-simulator.html` in a browser.

For the 3D and predator/prey versions, see [flock-simulator-3d](https://github.com/droogia/flock-simulator-3d).

## Features

- Classic boids rules: **separation**, **alignment** and **cohesion**
- Spatial grid for neighbor lookups, so it stays smooth with up to 800 boids
- Live controls panel (⚙ button, top-right) for rule weights, perception radius, max speed and max force
- Edge wrap or bounce, motion trails, and three color modes (acid green, hue cycle, monochrome) plus optional color by speed
- Three presets: **Flock**, **Murmuration** (tight, swirling flocks) and **Chaos**

## Controls

| Input | Action |
| --- | --- |
| Click / drag | Attract boids to the cursor |
| Right-click / drag | Repel boids from the cursor |
| Space | Pause / resume |
| ⚙ Controls | Open the parameter panel |

Touch input also works: touching the canvas attracts boids.

## Running

Play it online at the link above, or download or clone the repo and open `flock-simulator.html` (or `index.html`, which redirects to it).

## How it works

Each boid steers using three forces computed from nearby neighbors within the perception radius:

1. **Separation**: steer away from boids that are too close
2. **Alignment**: match the average heading of neighbors
3. **Cohesion**: steer toward the average position of neighbors

Each force is clamped to the max force and scaled by its slider weight. Neighbors come from a uniform spatial grid, so each boid only checks nearby cells instead of every other boid.
