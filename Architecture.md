# Architecture

The project uses small Lua modules with one clear owner for each part of the
prototype.

## Source files

| File | Responsibility |
| --- | --- |
| `Source/main.lua` | Creates the game and gives Playdate its `playdate.update()` callback. |
| `Source/game.lua` | Reads input, calculates frame time, updates the simulation, handles respawning, and controls draw order. |
| `Source/game/pool.lua` | Defines and draws the pool geometry. Supplies surface height and slope to the rider. |
| `Source/game/scene.lua` | Loads pool and landscape artwork, updates clouds, and draws scenery behind and in front of the rider. |
| `Source/game/clouds.lua` | Randomizes and recycles six cloud shapes across two depths, following the shared wind. |
| `Source/game/wind.lua` | Owns signed wind speed, target strength, and gradual direction changes. |
| `Source/game/rider.lua` | Owns rider state, crank movement, gravity, turns, takeoffs, and landing. |
| `Source/game/rider_renderer.lua` | Draws procedural wheels, frame and fork, then positions a masked rider sprite over them. |
| `Source/game/tuning.lua` | Holds shared bike, movement, turn, airborne, and sprite-alignment values. |
| `Source/ui/telemetry.lua` | Draws temporary crank, rider speed, turn power, and wind speed/direction readouts. |
| `Source/pdxinfo` | Playdate package metadata and launcher image path. |

Launcher artwork lives under `Source/launcher/`. Working artwork and separated
layers live under `Design/`.

## One frame of the game

`playdate.update()` calls `Game:update()` once per frame. The game then:

1. Reads crank position, crank change, and Down-button state.
2. Calculates `deltaTime` in seconds from Playdate's millisecond clock.
3. Updates the shared wind and passes its current speed to scene/cloud updates.
4. Passes input, time, and the pool into `Rider:update()`.
5. Replaces the rider with a fresh instance after a game over; weather persists.
6. Draws clouds, landscape, pool, rider, foreground pool, and finally telemetry.

Movement uses `deltaTime`, so it should behave similarly if the frame rate
changes. Values described as speeds are generally pixels per second rather than
pixels per frame.

## Rider states

The rider uses a small state machine:

| State | What updates |
| --- | --- |
| `riding` | Pedalling, pool gravity, rolling resistance, turns, and track position. |
| `airborne` | Vertical gravity, free movement, bike angle, and landing checks. |
| `gameOver` | No further rider movement; `Game` replaces the rider after its update in the same frame. |

`Rider:update()` is the gatekeeper. It runs only the functions relevant to the
current state, which prevents riding physics and airborne physics from acting on
the rider at the same time.

## Object lifetime and settings

`Game.new()` creates the pool, wind, rider and telemetry, plus the scene when
artwork is enabled. Randomness is seeded once at startup. Only the rider is
replaced after game over, so scenery, wind and cloud positions persist.

Settings have four homes:

| Location | Settings |
| --- | --- |
| Top of `game.lua` | Artwork, debug trace, rider sprite and cloud visibility toggles. |
| `game/tuning.lua` | Rider simulation and sprite alignment. |
| `Pool.new()` | Independent left/right pool endpoints and curve strengths. |
| Top of `game/wind.lua` and `game/clouds.lua` | Weather changes and cloud depth settings. |

Rebuild and restart after editing these values. Sprite images are prepared on
first use; cloud images and their scaled versions are prepared during scene
creation, rather than loaded on every frame.

## Playdate import behaviour

Playdate executes an imported file only once. A second `import` of that same
file does not return its table again. Do not treat it as a cached Lua `require`.

`rider.lua` imports tuning once and passes the table to
`RiderRenderer.draw(self, pool, tuning, riderSpriteEnabled)`. Keeping that
dependency explicit prevents the renderer from receiving `nil` on a repeated
import. Use the same approach for future shared modules.

## Drawing versus simulation

The simulation stores a central rider position and signed speed.
`rider_renderer.lua` then derives the two wheel positions from the pool slope,
wheelbase, and current rider state.

This distinction matters:

- Change simulation values to alter gameplay.
- Change drawing helpers to alter presentation.
- Scene artwork does not define collisions; the pool functions remain the
  riding surface even when the trace is hidden.
- If drawing and collision disagree, choose one source of truth rather than
  applying visual offsets that the simulation does not understand.

As the prototype grows, move another mechanic into its own module only when it
has settled enough that the separation makes the code easier—not harder—to
follow.
