# Boost Arena

A physics-based competitive car soccer game for the browser. It is a single self-contained HTML page built with Three.js (rendering) and cannon-es (physics), with no build steps or asset files.

**Play:** https://ghengis-gort.github.io/boost-arena/

## Game modes

- **Classic:** score in the opposing net on the main arena (8192 × 10240 × 2044 uu).
- **Ice Puck:** a heavy, low-friction puck on the main arena.
- **Seeker:** after a touch, the ball homes in on the other team's goal, faster with every touch. Unlimited boost.
- **Curveball:** the ball bends with its spin. Hold Q or E (LB or RB on a gamepad) as you hit it to curve the shot left or right. Topspin dips and backspin floats.
- **Rimshot:** a smaller court with a rim and basket at each end. The ball pops up at kickoff.
- **Shatterfloor:** a hexagonal arena with 70 tiles per side. Land hard shots to crack and open the other team's tiles, then drop the ball through a hole.

## Simulation

- Fixed 120 Hz physics step. All tuning values are kept in one configuration block in uu (1 uu = 1 cm).
- Speed-dependent steering angles, a powerslide, and wall and ceiling driving.
- Raycast suspension, jumps, double jumps, flips and air control.
- Bumps with knockback and a cooldown, and demolitions (including tail-first).
- Six selectable hitboxes: Balanced, Long, Flat, Narrow, Mid and Tall. Each has its own collision box and wheel layout.

## Graphics and performance

Settings → Graphics has four options:

- **Auto (default):** watches the frame rate and steps resolution and detail down, or back up, to hold up to 60 FPS. It remembers the level it settles on.
- **High:** up to 1.5× pixel density, 4× anti-aliasing and full reflective lighting.
- **Medium:** up to 1.25× pixel density and cheaper shading on the large arena surfaces.
- **Low:** 80% resolution and fewer particles.

Turn on Settings → Show FPS to see the frame rate and the current level. G toggles the glow effect.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Drive and steer. In the air: W/S pitch, A/D yaw |
| Q / E | Air roll left / right. On the ground: powerslide |
| Shift / right-click | Boost (works in the air) |
| Space / left-click | Jump. Press again within 1.25 s to flip (hold a direction) or double-jump |
| F / C | Toggle ball cam |
| Tab (hold) | Scoreboard |
| 1–4 | Quick chat |
| Esc | Pause menu: settings, restart, main menu |

A gamepad is supported too.

## Running locally

Open `index.html` in a browser. The game loads Three.js and cannon-es from cdn.jsdelivr.net, so it needs an internet connection.
