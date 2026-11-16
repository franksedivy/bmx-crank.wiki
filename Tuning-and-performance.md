# Tuning and performance

Values below were checked against game revision `798a5d2` on 18 October 2026.
Treat the code as the source of truth as tuning continues.

Rider values live in `Source/game/tuning.lua`; pool geometry lives in
`Pool.new()` in `Source/game/pool.lua`. Weather settings are documented in
[[Weather]], and asset placement in [[Scene-and-artwork|Scene and artwork]].

## Display toggles

These constants are grouped at the top of `Source/game.lua`:

| Variable | Current value | Effect |
| --- | --- | --- |
| `useSceneArtwork` | `true` | Enables scene artwork and clouds. False gives a white background and wireframe pool. |
| `showPoolTrace` | `false` | Overlays the physics curve in XOR colour over artwork. Wireframe mode always shows the curve. |
| `riderSpriteEnabled` | `true` | Shows the rider sprite over the procedural bike. Independent of scenery. |
| `cloudsEnabled` | `true` | Enables both moving cloud depths when scene artwork is enabled. Wind still updates when clouds are hidden. |

## Rider tuning

| Variable | Current value | Effect |
| --- | ---: | --- |
| `gravity` | `90` | Acceleration along the pool. Higher values pull the bike downhill more strongly. |
| `wheelBase` | `38` | Nominal wheel spacing, also used by lip-clearance and landing checks. |
| `wheelRadius` | `8` | Wheel size, surface offset, rotation rate, and some screen-bound checks. |
| `forkLength` | `20` | Front-wheel direction marker, measured from the axle. Visual only. |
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

`screenWidth` and `screenHeight` mirror Playdate's 400 × 240 display and are
used for off-screen game-over checks.

## Sprite alignment

These values also live in `game/tuning.lua`. Source coordinates refer to the
64 × 64 PNG, while offsets are in rendered pixels in the bike's local space.

| Variable | Current value | Effect |
| --- | --- | --- |
| `riderSpritePath` | `images/rider/default-side` | Sprite asset path without the PNG/PDI extension. |
| `riderSpriteScale` | `1.4` | Uniform base scale. |
| `riderSpriteOffsetX` | `0` | Shift forward along the bike; mirrors when facing left. |
| `riderSpriteOffsetY` | `0` | Shift down relative to the bike; negative raises it. |
| `riderSpriteAngleOffset` | `0` | Extra clockwise degrees for a right-facing rider; mirrored when facing left. |
| `riderSpritePivotX` / `riderSpritePivotY` | `31.5` / `49` | Axle midpoint in source-image pixels. |
| `riderSpriteWheelBase` | `27` | Source-image wheel spacing; places the two wheel-erasure masks. |
| `riderSpriteWheelMaskRadius` | `8` | Radius cleared around each static wheel in the cached sprite copy. |

Adjust the pivot and masks if the source wheels move in Aseprite. The renderer
does not change the PNG on disk. Rebuild/restart to regenerate its cached copies.

## Pool tuning

| Variable | Current value | Effect |
| --- | ---: | --- |
| `leftX` | `15` | X coordinate of the actual left lip and takeoff threshold. Moving it right narrows/steepens that side. |
| `rightX` | `345` | X coordinate of the actual right lip and takeoff threshold. Moving it left narrows/steepens that side. |
| `centerX` | `200` | Lowest-point X, where the two curves join. Must be between the lip X positions. |
| `bottomY` | `239` | Lowest-point Y; the display's last visible row. Smaller values raise the bottom. |
| `leftLipY` | `195` | Height at `leftX`, also used by the left deck and jump/landing logic. Smaller values raise it. |
| `rightLipY` | `165` | Height at `rightX`, also used by the right deck and jump/landing logic. Smaller values raise it. |
| `leftShapePower` | `14` | Left curve strength. Higher values flatten the bottom and concentrate the rise near the edge. |
| `rightShapePower` | `8` | Right curve strength, independent of the left. |

Keep both lip Y values numerically below `bottomY`, and both powers greater
than 1 for a smooth, flat join. Each side's width and depth are derived rather
than separately tuned. The old `halfWidth` setting is no longer used.

To match artwork, enable `showPoolTrace`, place the bottom, place each lip
using its X/Y pair, then adjust each shape power. Check wheel contact and
takeoff in both directions after changing geometry.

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
| Steeper wall on one side | Raise that side's shape power, or narrow its width by moving its lip inward | Large changes to slope-dependent physics near the lip. |
| Larger bike | Raise `wheelBase` and/or `wheelRadius` | Lip detection and pool clearance must be retested. |
| Reposition the artwork over the bike | Adjust sprite offsets and scale | Source-wheel masks and pivot must still match the PNG. |
| Faster clouds | Raise wind strength or cloud `windMultiplier` | Far clouds should remain slower than near clouds for a clear depth effect. |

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

The current renderer already loads scene assets once, caches rider sprite
copies, pre-scales cloud variants, and reuses cloud objects when recycling.

Likely optimisation opportunities later include:

- Caching the procedural pool trace if its line-by-line drawing becomes costly;
  the detailed pool and landscape are already images.
- Disabling telemetry and console logging in production builds.
- Avoiding new tables, images, or strings inside per-frame update functions.
- Updating only the subsystem required by the current rider state.
- Profiling per-frame sprite rotation/scaling before considering cached angles;
  the rider currently combines a sprite with procedural wheels.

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
