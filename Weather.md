# Weather

The game has one persistent wind model and a two-depth cloud renderer.
Weather currently affects scenery and telemetry; jump influence remains in
[[Ideas]].

## Shared wind

`Game` creates `Wind` once, updates it before the scene, then supplies the same
`wind:getSpeed()` value to cloud motion and telemetry. It is a signed value in
pixels per second: positive blows right and negative blows left.

Settings are at the top of `Source/game/wind.lua`:

| Setting | Current value | Effect |
| --- | --- | --- |
| `initialSpeed` | `-12` | Starts with leftward wind. |
| `minimumSpeed` / `maximumSpeed` | `6` / `20` | Range of target strength after each reversal. |
| `minimumChangeInterval` / `maximumChangeInterval` | `20` / `45` | Random seconds between choosing opposite target directions. |
| `acceleration` | `2.5` | Maximum change in wind speed per second, in px/s². |

After the countdown expires, the target direction flips and a new strength is
selected. Actual speed approaches the target gradually, passing through zero.
The 20–45 second interval is between target changes; visible reversal occurs
after the wind has slowed through calm.

Wind persists through rider respawns and continues even when artwork or clouds
are disabled. It is not yet passed to the rider's physics update.

## Two cloud depths

`Source/game/clouds.lua` loads six shapes and prepares their scaled images at
startup. Far clouds draw first; near clouds draw over them. Both sit behind the
landscape and rider. Depth comes from differences in size and motion, without
a camera-relative scrolling system.

The settings table configures each layer:

| Setting | Far | Near | Meaning |
| --- | --- | --- | --- |
| `count` | `2` | `2` | Fixed number of reusable instances; 0 empties that depth. |
| `scale` | `0.6` | `1` | Image size, prepared once. |
| `windMultiplier` | `0.35` | `1` | Fraction of global wind speed applied at that depth. |
| `minimumY` / `maximumY` | `45` / `80` | `65` / `110` | Range of each cloud's top-edge Y. |
| `minimumGap` / `maximumGap` | `35` / `100` | `50` / `140` | Random off-screen entry gap when recycling. |

Initial clouds are distributed across the screen. Each instance chooses a
random shape, horizontal flip, height and speed multiplier from 0.85 to 1.15:

```text
cloud speed = wind speed × depth windMultiplier × instance speedMultiplier
cloud X += cloud speed × deltaTime
```

No camera or rider speed is involved. At zero wind, clouds stop.

## Recycling and reversals

Clouds fully leaving the downwind edge are reused at the opposite, upwind edge,
with fresh properties and spacing behind other incoming clouds. Leftward wind
re-enters from the right; rightward wind re-enters from the left. A reversal
also handles clouds waiting off-screen on the previous entry side.

Movement keeps fractional X positions internally and rounds only when drawing.
Images are reused and no new cloud tables are allocated during recycling.
Rider respawns do not restart the sky.

Set `cloudsEnabled = false` in `game.lua` to disable cloud loading, rendering and
updates. `useSceneArtwork = false` also omits the cloud scene. Neither stops
the shared wind model.

## Adding shapes or changing the feel

Export one cloud per transparent PNG in `Source/images/clouds/`, then add its
extensionless path to `imagePaths` in `clouds.lua`. All listed images are required
when clouds are enabled. Shapes may repeat within or between layers.

For stronger wind, change wind strength. For more visible depth, reduce the far
layer's scale or multiplier. For slower reversals, lower wind acceleration.
Rebuild/restart after changing assets, scaling, counts, or settings.

## Telemetry

The HUD shows crank position/change, signed rider speed, turn-power percentage,
and wind strength. `<` means wind moving left, `>` right, and `-` indicates
approximately calm. Displayed wind is the actual eased speed, not its target
or a depth-adjusted cloud speed.
