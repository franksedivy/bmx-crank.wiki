# Tuning and performance

Most rider tuning values are grouped at the top of
`Source/game/rider.lua`. Pool geometry lives in `Pool.new()` inside
`Source/game/pool.lua`.

## Rider tuning

| Variable | Current value | Effect |
| --- | ---: | --- |
| `gravity` | `90` | Acceleration along the pool. Higher values pull the bike downhill more strongly. |
| `wheelBase` | `48` | Distance between the temporary wheels. Also affects lip-clearance checks. |
| `wheelRadius` | `12` | Wheel size, surface offset, rotation rate, and some screen-bound checks. |
| `wheelMarkerOrbitRadius` | `7` | Distance of the white rotation marker from each wheel centre. Visual only. |
| `wheelMarkerRadius` | `2` | Size of the rotation marker. Visual only. |
| `speedGainPerDegree` | `0.3` | Speed added per degree of forward crank movement. |
| `rollingResistance` | `35` | Speed lost per second on every part of the pool. |
| `maximumSpeed` | `280` | Clamp for forward and reverse surface speed. |
| `minimumTurnHeight` | `8` | Hop height from the shortest valid charge. |
| `maximumTurnHeight` | `42` | Hop height at full charge. |
| `maximumChargeDuration` | `1.0` | Seconds required to reach 100% turn power. |
| `minimumTurnDuration` | `0.25` | Duration of a minimally charged turn. |
| `maximumTurnDuration` | `0.55` | Duration of a fully charged turn. |
| `turnPoseCount` | `4` | Number of temporary poses used by the 180 animation. |
| `airborneGravity` | `420` | Vertical acceleration during a jump. Higher values make jumps shorter and faster. |
| `stallSettleDuration` | `0.3` | Duration of dormant lip-stall settling code. No current gameplay effect. |

`screenWidth` and `screenHeight` mirror Playdate's 400 × 240 display and are
used for off-screen game-over checks.

## Pool tuning

| Variable | Current value | Effect |
| --- | ---: | --- |
| `leftX` / `rightX` | `10` / `390` | Horizontal positions of the pool lips. |
| `centerX` | `200` | Horizontal centre of the pool. |
| `halfWidth` | `190` | Distance from the centre to either lip. Keep this consistent with the lip positions. |
| `lipY` | `95` | Height of both lips and decks. Smaller values place them higher. |
| `bottomY` | `220` | Pool-bottom height. Larger values place it lower. |
| `depth` | calculated | `bottomY - lipY`; do not tune independently. |
| `shapePower` | `4` | Controls how flat the centre is and how quickly the walls steepen near the lips. |

Changing pool geometry affects much more than its outline. It changes gravity,
horizontal velocity, wheel contact, lip timing, launch angle, and landing
placement. Change one geometry value at a time and test both sides of the pool.

## Useful tuning recipes

| Desired result | First variable to try | Watch for |
| --- | --- | --- |
| Faster acceleration from the crank | Raise `speedGainPerDegree` slightly | Reaching maximum speed too easily. |
| Longer coasting | Lower `rollingResistance` | Endless oscillation with little player input. |
| More momentum from wall to wall | Raise `gravity` or lower resistance | Uncontrollable lip exits. |
| Higher jumps | Lower `airborneGravity` or raise takeoff speed | Long, floaty jumps and delayed input feedback. |
| Faster charge | Lower `maximumChargeDuration` | Accidental full-power turns. |
| Steeper-looking walls | Raise `shapePower` gradually | Large changes to slope-dependent physics near the lip. |
| Larger bike | Raise `wheelBase` and/or `wheelRadius` | Lip detection and pool clearance must be retested. |

## Safe tuning loop

1. Choose one visible behaviour to change.
2. Adjust one variable by a small amount.
3. Test left and right movement in the Simulator.
4. Test forward-facing and backwards-riding cases.
5. Check takeoff, apex, landing, missed takeoff, and respawn.
6. Verify promising changes on physical Playdate hardware.
7. Commit a known-good checkpoint before changing another coupled system.

Temporary telemetry is intentionally useful here. Add a readout before guessing
at an invisible value, then remove or hide it once the mechanic is stable.

## Performance guidance

Keep the Lua version until profiling on the physical Playdate shows a real
bottleneck. The current project is small, so clarity is more valuable than
micro-optimisation.

Likely optimisation opportunities later include:

- Pre-rendering the static pool and background instead of drawing the pool line
  segments every frame.
- Disabling telemetry and console logging in production builds.
- Avoiding new tables, images, or strings inside per-frame update functions.
- Updating only the subsystem required by the current rider state.
- Replacing temporary procedural bike drawing with appropriately sized sprites.

Measure frame time and memory on the device before rewriting Lua in C. Optimise
the most expensive measured operation, then re-measure to confirm the change.

## Adding a mechanic

When introducing a new mechanic:

1. Decide which module owns its state.
2. Add the smallest state required to represent it.
3. Update it in exactly one rider state where possible.
4. Expose temporary telemetry if the behaviour is hard to observe.
5. Keep collision and drawing based on the same geometry.
6. Test the failure path as well as the successful path.
7. Document new tuning values here while their purpose is still clear.
