# Boost Arena

A browser 3D vehicular soccer game: rocket-powered cars, a big ball, two goals. It is a single self-contained HTML page built with Three.js (rendering) and cannon-es (physics). There are no build steps or asset files.

**Play:** https://ghengis-gort.github.io/boost-arena/

## Features

- Driving, boost, jumps, double jumps and 360° flips, all tuned to fixed simulation constants.
- Supersonic demolitions with a 3 s respawn, flip resets, dedicated air roll, and wavedashes.
- 1v1, 2v2 and 3v3 against bots, plus a solo free-play mode.
- Instant goal replays from a broadcast camera at 0.65× speed. Press Space to skip.
- A live scoreboard (hold Tab) and quick chat (keys 1–4).
- Custom paint, accent and boost colours.
- Mutators: Low-G, Zero-G, Boomer ball and unlimited boost.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Drive and steer. In the air: W/S pitch, A/D yaw |
| Q / E | Air roll left / right. On the ground: drift |
| Shift / right-click | Boost (works in the air) |
| Space / left-click | Jump. Press again within 1.25 s to flip (hold a direction) or double-jump |
| F / C | Toggle ball cam |
| Tab (hold) | Scoreboard |
| 1–4 | Quick chat |
| Esc | Pause menu |

A gamepad is supported too.

## Running locally

Open `index.html` in a browser. The game loads Three.js and cannon-es from cdn.jsdelivr.net, so it needs an internet connection.
