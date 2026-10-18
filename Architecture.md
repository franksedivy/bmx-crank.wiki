# Architecture

The project uses small Lua modules with one clear owner for each part of the
prototype.

## Source files

| File | Responsibility |
| --- | --- |
| `Source/main.lua` | Creates the game and gives Playdate its `playdate.update()` callback. |
| `Source/game.lua` | Reads input, calculates frame time, updates the simulation, handles respawning, and controls draw order. |
| `Source/game/pool.lua` | Defines and draws the pool geometry. Supplies surface height and slope to the rider. |
| `Source/game/rider.lua` | Owns rider state, crank movement, gravity, turns, takeoffs, landing, and temporary bike drawing. |
| `Source/ui/telemetry.lua` | Draws temporary crank, speed, and turn-power readouts. |
| `Source/pdxinfo` | Playdate package metadata and launcher image path. |

Launcher artwork lives under `Source/launcher/`. Working artwork and separated
layers live under `Design/`.

## One frame of the game

`playdate.update()` calls `Game:update()` once per frame. The game then:

1. Reads crank position, crank change, and Down-button state.
2. Calculates `deltaTime` in seconds from Playdate's millisecond clock.
3. Passes input, time, and the pool into `Rider:update()`.
4. Replaces the rider with a fresh instance after a game over.
5. Clears the screen and draws telemetry, the pool, and the rider.

Movement uses `deltaTime`, so it should behave similarly if the frame rate
changes. Values described as speeds are generally pixels per second rather than
pixels per frame.

## Rider states

The rider uses a small state machine:

| State | What updates |
| --- | --- |
| `riding` | Pedalling, pool gravity, rolling resistance, turns, and track position. |
| `airborne` | Vertical gravity, free movement, bike angle, and landing checks. |
| `gameOver` | No movement; `Game` respawns the rider on the next update. |
| `lipStall` | Experimental settling logic. The state remains in the code but is not currently entered. |

`Rider:update()` is the gatekeeper. It runs only the functions relevant to the
current state, which prevents riding physics and airborne physics from acting on
the rider at the same time.

## Drawing versus simulation

The simulation stores a central rider position and signed speed. Drawing then
derives the two wheel positions from the pool slope and wheelbase.

This distinction matters:

- Change simulation values to alter gameplay.
- Change drawing helpers to alter presentation.
- If drawing and collision disagree, choose one source of truth rather than
  applying visual offsets that the simulation does not understand.

As the prototype grows, a useful next separation would be moving airborne and
turn behaviour into focused modules. Do this only when those mechanics have
settled enough that the split makes them easier—not harder—to follow.
