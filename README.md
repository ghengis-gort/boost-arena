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

## Online with friends

Press **Online**, type your name and **Create a room**. You get a 4-letter code; your friends press **Online**, type the code and **Join**. Up to 6 players, no accounts.

- Pick a team in the lobby. The person who made the room (the host) picks the mode, team size and arena, and bots can fill the empty spots.
- The host's game runs the match and sends everyone about 30 updates a second. Everyone else sends their controls and sees the match about a tenth of a second behind, smoothed out between updates.
- Rooms run on the same free Supabase Realtime project as Storm Chaser (in the `boost-` channel), with direct browser-to-browser connections when the network allows. If a school or work network blocks those, play still works through the server, just less smoothly.
- The host should keep the game on screen. If the host leaves, the match ends and the next player becomes host. If anyone else leaves, a bot takes over their car.

## Training

Three drills, ten shots each, the same ten every time, with a best score and bronze, silver and gold medals:

- **Striker:** score on the orange goal. Faster goals are worth more.
- **Aerial:** hit high balls before they land. An aerial hit is worth 50; a goal off an aerial is worth the most.
- **Goalie:** shots come at your goal. A save is worth 100, or 150 if you clear the ball past halfway.

Press R to skip a shot.

## Ranks and unlocks

Win timed matches (against bots or online) to earn rank points: +25 for a win, −15 for a loss, 50 points per division. The ranks go Bronze, Silver, Gold, Platinum, Diamond and Champion (I, II and III each), then Grand Champion. Once you reach a new tier you can't drop out of it. Free play, endless (∞) matches and training don't count.

Ranking up unlocks:

- **Cars:** Retro 86, Dune Rat, Brute GT, Hyperion and the chrome Royale (Grand Champion).
- **Decals:** Racing Stripes, Flames, Lightning, Tiger, Checkered, Halftone and Wave, painted in your accent color.
- **Goal explosions:** Confetti, Fireworks, Shockwave, Vortex, Supernova, Thunderstorm and Crown. Your explosion goes off when you score.

Click the rank badge at the top of the menu to see every unlock and the rank it needs. Progress is saved in the browser.

## Arenas

The stadium comes in four versions: **Standard**, **Night** (stars, a full moon and floodlight beams), **Rain** (a thunderstorm with lightning and a wet, shiny pitch) and **Snow** (falling snow on a frosty white pitch). They only change the look and sound; the ball and cars play the same in all four.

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
| R | Reset your car (solo free play) or skip a training shot |

A gamepad is supported too.

## Running locally

Open `index.html` in a browser. The game loads Three.js and cannon-es from cdn.jsdelivr.net, so it needs an internet connection. Online rooms need it too.
