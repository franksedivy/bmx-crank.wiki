# Scene and artwork

`Source/game/scene.lua` owns scenery. It loads the full-screen layers once and
draws them around the rider; `rider_renderer.lua` owns bike and rider drawing.

## Draw order and asset paths

Paths below are relative to the game repository's `Source/` folder.

| Order | Content | Asset |
| --- | --- | --- |
| 1 | Far clouds | Random instances of `images/clouds/cloud-a.png` through `cloud-f.png`, scaled down. |
| 2 | Near clouds | Instances of the same six shapes, larger and faster. |
| 3 | City and landscape | `images/background.png` |
| 4 | Main pool | `images/pool/middle.png` |
| 5 | Optional physics trace | Drawn from `Pool:getY()` with XOR colour. |
| 6 | Bike and rider | Procedural wheels/frame/fork plus `images/rider/default-side.png`. |
| 7 | Front of pool | `images/pool/front.png` |
| 8 | Telemetry | Drawn last so scenery cannot cover it. |

The front layer hides the rider wherever its pixels are opaque. Both black and
white pixels can obscure the bike; pixels outside the foreground must be
transparent, not filled white. This draw order can also support foreground
spectators later.

## Exporting artwork

- Pool and landscape layers use a **400 × 240** canvas, drawn at `(0, 0)`.
- Export crisp black and white with transparency where lower layers should show.
- Clouds are tightly cropped individual PNGs; they do not need full-screen canvases.
- The default rider image is **64 × 64**, facing right on a transparent canvas.
- Keep editable artwork and larger sources under `Design/`; export game assets
  under `Source/images/`.

The main pool image is required when artwork is enabled. Landscape and front
pool layers are optional. When enabled, clouds require all paths listed in
`clouds.lua`, and the rider overlay requires `riderSpritePath`.

The compiler converts PNG files into `.pdi` files. Lua image paths omit the
extension; file-existence checks use `.pdi`. Rebuild and restart after changing
an export. `Scene` checks that full-screen layers are exactly 400 × 240.

## Matching the pool to the image

Artwork is visual; it does not generate collision geometry. Enable
`showPoolTrace` in `game.lua` while adjusting `Pool.new()` settings:

1. Place the bottom with `centerX` and `bottomY`.
2. Position the left lip using `leftX` and `leftLipY`.
3. Position the right lip using `rightX` and `rightLipY`.
4. Adjust the two shape powers to bring each wall closer to the artwork.
5. Test both travel directions and both takeoff sides.

The original pool artwork uses perspective, while the riding model is a single
2D path. Choose a clear riding line rather than trying to fit every visible
rim at once. Hiding the trace only hides the debug drawing, not its physics.

## Positioning the rider sprite

The renderer keeps the programmatic wheels and their rotating white markers.
On first use it copies the rider PNG, clears circles over its static wheels,
then prepares a mirrored copy. The source PNG is not edited.

The sprite is anchored at its source axle midpoint, positioned between the
procedural wheels, and rotated with the bike. Ground turns also compress its
width and switch its mirrored image as the temporary 180 animation progresses.

In `game/tuning.lua`, use offsets to shift the overlay, scale to resize it, and
angle offset to fine-tune rotation. Pivot and wheel-mask settings describe the
source image itself. See [[Tuning-and-performance|Tuning and performance]] for
all current values. `riderSpriteEnabled` lives with the other visibility
toggles in `game.lua`.

## Working sources

| Folder | Contents |
| --- | --- |
| `Design/Launcher/Layers/` | Original separated cover art, including pool and landscape. |
| `Design/Landscape/` | Landscape source and generation prompt. |
| `Design/Rider/` | Side-view rider source and generation prompt. |
| `Design/Clouds/` | Cloud sources, prompts, and Swift crop/export helpers. |

`images/clouds/far.png` is the retained combined source sheet and is no longer
drawn directly. `split-clouds.swift` extracts the first three clouds without
resampling; `export-cloud.swift` trims and converts individual generated clouds.
