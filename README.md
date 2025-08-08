# Neon Snake

A modern, single-file Snake game built with vanilla JavaScript and HTML5 Canvas. Grid-precise gameplay with smooth, interpolated rendering, neon visuals, particles, mobile controls, and persistent high score.

## Quick Start
- Open `snake.html` in any modern browser. No build step or dependencies.
- Works offline. For best clarity, run at 100% browser zoom.

## Features
- Grid logic with silky interpolation and easing on turns
- Levels: every 5 foods increases speed and shifts background hue
- Game states: Menu, Playing, Paused, Game Over, High Score
- Persistent high score using `localStorage`
- Mobile support: on-screen D-pad and swipe gestures
- Neon/blur glow, subtle grid, particle burst on eat
- Adaptive canvas scaling with devicePixelRatio handling

## Controls
- Movement: Arrow Keys or WASD
- Pause/Resume: P or Space
- Restart: R (from Game Over)
- High Score panel: H (toggle while not playing)
- Menu: Esc (from overlays)
- Touch: swipe or tap the on-screen arrows

## Configuration
Settings live at the top of `snake.html` inside the `CONFIG` object:

```js
const CONFIG = {
  GRID_COLS: 24,
  GRID_ROWS: 24,
  LEVEL_FOOD_THRESHOLD: 5,
  INITIAL_SPEED_CELLS_PER_SEC: 7,      // starting speed
  SPEED_INCREMENT_PER_LEVEL: 1.2,      // added (cells/s) on each level up
  MIN_TICK_MS: 55,                     // clamp for very high speeds
  PARTICLES_PER_FOOD: 18,
  PARTICLE_LIFETIME: 0.7,              // seconds
  BASE_GLOW: 16
};
```
- Increase `GRID_COLS/GRID_ROWS` for a larger playfield.
- Tweak speed via `INITIAL_SPEED_CELLS_PER_SEC` and `SPEED_INCREMENT_PER_LEVEL`.
- Adjust visuals with `PARTICLES_PER_FOOD`, `PARTICLE_LIFETIME`, and `BASE_GLOW`.

## How It Works
- Fixed-timestep game logic with an accumulator determines grid moves.
- Rendering uses interpolation between previous and current snake states for smooth motion.
- Input queue prevents 180° reversals and captures quick turns between ticks.
- Particles are updated per-frame and rendered with neon glow.
- The canvas scales to the viewport and respects device pixel ratio.

## Extending
- Obstacles: store wall cells and block `spawnFood()` from using them; check collisions in `updateTick()`.
- Wrap-around mode: replace wall collision with modulo arithmetic on the head position.
- Skins: modify colors in `render()` and `BASE_GLOW`.
- Sounds: trigger short audio on eat and game over.

## Files
- `snake.html` — entire game (HTML/CSS/JS) in one file.

## Notes
- High score key: `neon-snake.highscore.v1` in `localStorage`.
- Safari/iOS blur and selection behaviors are supported via `-webkit-` fallbacks.