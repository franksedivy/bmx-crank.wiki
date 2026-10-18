# BMX Crank wiki

Welcome to the BMX Crank wiki!

BMX Crank is an early Playdate prototype exploring a BMX rider whose speed,
turns, and tricks are controlled with the crank and buttons.

The current goal is not realistic physics. It is a small, understandable model
that can be tuned quickly while the core game feel is discovered.

## Current playable loop

1. Rotate the crank forwards to pedal in the direction the rider is facing.
2. Momentum and gravity carry the bike through the pool.
3. Hold Down to charge a turn, then release it before reaching a lip.
4. A prepared takeoff rises above the lip and returns to the pool.
5. Missing the takeoff sends the rider off-screen and respawns the run.

The rider is currently represented by two wheels and a line. The white marker
inside each wheel makes its rotation visible while the movement model is being
tuned.

## Wiki contents

- [[Architecture]] — files, responsibilities, and frame flow.
- [[Mechanics]] — movement, gravity, turns, takeoffs, and landing.
- [[Tuning-and-performance|Tuning and performance]] — important variables,
  common adjustments, and optimisation guidance.

## Prototype status

The following areas are deliberately temporary:

- Takeoffs use a simplified vertical trajectory.
- Landing checks only the lip height, not wheel-by-wheel collision.
- The charged turn and takeoff preparation currently share the Down button.
- Lip-stall code exists in `rider.lua`, but its trigger is disabled.
- Telemetry and console messages are development tools, not final UI.

Keep these limitations visible when changing the game. It is usually better to
replace one temporary system cleanly than to add exceptions around it.
