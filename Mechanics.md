# Mechanics

## Coordinate system

The Playdate screen is 400 × 240 pixels.

- X increases from left to right.
- Y increases from top to bottom.
- A smaller Y value therefore means something has moved upward.
- Simulation angles and wheel rotation use radians; sprite angle offsets and
  the final `drawRotated()` call use degrees.

This inverted Y axis is the reason airborne gravity adds to vertical velocity:
a positive vertical velocity moves the rider downward.

## Pool surface

`Pool:getY(x)` returns the track height at an X position. The current pool is a
power curve with independent left and right settings:

```text
width = centerX - leftX          (left side)
width = rightX - centerX         (right side)
distance = abs(x - centerX) / width
depth = bottomY - that side's lipY
y = bottomY - depth × distance^that side's shapePower
```

The curve passes through `(leftX, leftLipY)`, `(centerX, bottomY)`, and
`(rightX, rightLipY)`. Width is derived from the endpoints; the former shared
`halfWidth`, `lipY`, `depth`, and `shapePower` settings have been replaced.
`getLipY(side)`, `getShapePower(side)`, and `getWidth(side)` select the
appropriate side, using negative for left and positive for right.

`Pool:getSlope(x)` is the derivative of that same curve. The rider uses it for
gravity, horizontal movement on steep walls, wheel placement, takeoff angle,
and landing placement.

The two functions must remain a matched pair. Changing the visible curve without
changing its slope calculation will make the bike appear detached from the
track or cause gravity to act in the wrong direction.

## Signed speed and facing

`rider.speed` describes movement along the pool surface:

- Positive speed moves toward the right.
- Negative speed moves toward the left.
- `rider.facing` is `1` for right and `-1` for left.

Speed and facing are intentionally independent. A rider may roll backwards
without automatically turning the bike around.

Only positive crank movement currently pedals the bike. It adds speed in the
facing direction:

```text
speed += crankChange × speedGainPerDegree × facing
```

## Gravity and resistance

While riding, the local pool slope turns gravity into acceleration along the
surface. The tangent length normalises the slope so very steep walls do not
produce unbounded acceleration.

Rolling resistance removes a fixed amount of speed per second and never pushes
through zero. Finally, speed is clamped to `maximumSpeed` in either direction.

The order is currently:

1. Pedalling
2. Gravity
3. Resistance
4. Turn animation
5. Position and lip detection

Changing this order can subtly change game feel, especially near zero speed.

## Wheel placement

Each wheel begins with a contact point on the pool. `getWheelCenter()` moves the
wheel centre one radius away from the surface along its normal, keeping the
wheel visually above the track on slopes.

The horizontal distance between wheel contacts is shortened on steep surfaces.
This approximates a rigid wheelbase projected onto the screen.

Wheel rotation is based on surface speed divided by wheel radius. The white
wheel marker makes the direction and approximate rate visible.

A short fork identifies the front wheel. The default rider sprite is drawn
over the procedural bike, with its static wheels removed from a cached copy.
See [[Scene-and-artwork|Scene and artwork]] for alignment controls.

## Charged turns

Pressing Down starts a timer. `getTurnPower()` converts elapsed charge time into
a value from 0 to 1. Releasing Down uses that value to choose the turn height
and duration.

Inside the code, the Down-button values are named `actionPressed`,
`actionReleased`, and `actionHeld`. This keeps the input neutral because the
same physical control currently prepares both turns and takeoffs.

The temporary ground turn uses:

- A parabolic vertical offset for the small hop.
- Four quantised poses for the 180-degree visual.
- A facing swap halfway through the animation.

Releasing a charged turn also stores `takeoffPrepared`. This lets the player
release before reaching the lip instead of holding the button until the exact
takeoff frame.

Currently any nonzero released charge prepares a takeoff, with no timing window
or automatic expiry. Holding Down through the lip also succeeds. Charge scales
the ground hop height and duration; it does not yet add launch energy to the
ramp jump.

## Lip detection and takeoff

The bike does not leave when its leading wheel first crosses a lip. The rider
records which side is being straddled and waits for the trailing wheel to clear.
This avoids launching while half the bike is still inside the pool.

When the trailing wheel clears:

- A held or previously prepared turn starts a successful takeoff.
- No prepared action starts the missed-takeoff path.

If momentum runs out while straddling, the straddling flag is cleared and
gravity can pull the rider naturally back into the pool.

## Airborne and landing loop

A prepared takeoff currently uses deliberately simplified physics:

- X stays fixed at the lip.
- Initial vertical velocity is the negative magnitude of riding speed.
- `airborneGravity` slows the ascent, then accelerates the fall.
- The bike eases from the lip angle toward horizontal at the apex and back.
- The stored intended facing is applied at the apex; the visual sprite still
  follows the temporary airborne-angle model.

On the way down, crossing that side's lip height lands the rider just inside the pool.
Downward velocity is converted into signed inward surface speed so the bike
continues into the bowl and begins gaining speed again.

A missed takeoff instead follows the lip tangent. Leaving the screen changes
the state to `gameOver`, and `Game` creates a fresh rider.

This is a useful proof of the loop, but it is not yet a general collision or
landing system.

The prepared takeoff consumes the charge/preparation flags and cancels the
ground turn animation. Its initial height is that side's lip height minus the
wheel radius. Landing places the centre a projected half-wheelbase plus one
pixel inside the lip, and inward speed is clamped to `maximumSpeed`.

## Weather boundary

Wind is currently a shared visual-weather value used by clouds and telemetry.
It is not passed into `Rider:update()` and does not change jumps, gravity,
pedalling, or landing yet. See [[Weather]] for its current behaviour and
[[Ideas]] for the planned jump interaction.
