# Tuning

Every setting lives on the Coop Carry Component under **Settings**, grouped below as they appear in the Details panel. Each prop instance can have its own values. Settings for the pawn's Coop Interactor Component are listed in the [API reference](BlueprintAPI.md#settings).

## Admission

| Setting | Default | Description |
| --- | --- | --- |
| `bAllowGrab` | true | Accept grab requests. |
| `bAllowThrow` | true | Accept throws. A normal release always works. |
| `MaxHolders` | 2 | Maximum number of players holding the prop at once. Minimum 1. |
| `MinimumBodyMassKg` | 0 kg | Smallest prop mass this component accepts. 0 means no lower limit. |
| `MaximumBodyMassKg` | 0 kg | Largest prop mass this component accepts. 0 means no upper limit. |

## Cooperation

| Setting | Default | Description |
| --- | --- | --- |
| `LiftCapacityPerHolderKg` | 0 kg | Mass each holder can lift. The server moves the prop only while the holders' combined capacity covers its mass. 0 turns the check off, so one holder can always lift. |
| `TranslationInfluence` | Equal | How holders share control of the prop's position. `Equal` weights everyone the same. `PrimaryWeighted` gives the longest-standing holder extra weight. |
| `RotationInfluence` | Equal | The same choice for rotation. |
| `PrimaryHolderWeight` | 1 | Extra weight for the primary holder in `PrimaryWeighted` modes. Must be greater than 0. |

## Validation

These limits decide what the server accepts from each holder.

| Setting | Default | Description |
| --- | --- | --- |
| `MaxGrabReachCm` | 300 cm | Maximum distance from the pawn's view to the grab point. |
| `MaxIntentReachCm` | 350 cm | Maximum distance from the pawn's view to its grip target while holding. |
| `MaxIntentReceiveRate` | 60 Hz | Maximum grip-target updates per second the server accepts from each holder. |
| `MaxIntentMoveSpeedCmPerSecond` | 650 cm/s | Fastest a grip target may move. |
| `MaxIntentRotationDegreesPerSecond` | 180 deg/s | Fastest a grip target may rotate. |
| `InputTimeoutSeconds` | 0.75 s | A holder who sends no valid grip target for this long is released. |
| `MaxGripErrorCm` | 250 cm | Distance between a holder's target and their grip point on the prop that counts as a broken grip. |
| `SustainedGripErrorSeconds` | 0.35 s | How long a grip can stay broken before that holder is released. |

## Grip

| Setting | Default | Description |
| --- | --- | --- |
| `GrabTraceChannel` | Visibility | Collision channel for the line-of-sight check from the pawn's view to the grab point. |
| `GripSurfaceToleranceCm` | 20 cm | How far the grab point may be from the prop's collision surface. |
| `GripAnchorMode` | Surface | `Surface` grips where the player aimed. `Socket` snaps to the nearest socket in `GripSocketNames`. |
| `GripSocketNames` | empty | Socket names on the prop's mesh. Used in `Socket` mode only. |
| `GripLocalOffset` | 0, 0, 0 | Prop-local offset added to the grip point, in cm. |

## Orientation

| Setting | Default | Description |
| --- | --- | --- |
| `RotationPolicy` | FollowTarget | `FollowTarget` turns the prop with the holders' targets. `PreserveInitial` keeps the orientation it had when grabbed. `Free` leaves rotation to physics. |
| `GripRotationOffset` | 0, 0, 0 | Prop-local rotation offset applied to the grip target. |

## Handle

The server moves the prop with a physics handle. These settings control how it feels.

| Setting | Default | Description |
| --- | --- | --- |
| `LinearStiffness` | 7500 | How strongly the prop is pulled toward its target position. |
| `LinearDamping` | 200 | Resistance to linear motion. Reduces oscillation. |
| `AngularStiffness` | 1500 | How strongly the prop is turned toward its target rotation. |
| `AngularDamping` | 500 | Resistance to rotation. |
| `bSoftLinearConstraint` | true | Use the physics handle's soft linear constraint. |
| `bSoftAngularConstraint` | true | Use the physics handle's soft angular constraint. |
| `bInterpolateHandleTarget` | true | Smooth target changes instead of applying them instantly. |
| `HandleInterpolationSpeed` | 50 per second | Interpolation speed when `bInterpolateHandleTarget` is on. |
| `MaxHandleMoveSpeedCmPerSecond` | 650 cm/s | Fastest the prop's target may move. |
| `MaxHandleRotationDegreesPerSecond` | 180 deg/s | Fastest the prop's target may rotate. |
| `MassScalingMode` | MassAware | `MassAware` scales the stiffness and damping by the prop's mass. `Fixed` uses them as set. |
| `ReferenceMassKg` | 20 kg | Mass at which the mass-aware scale is 1. Must be greater than 0. |
| `MinimumMassScale` | 0.25 | Lowest mass-aware scale. Must be greater than 0. |
| `MaximumMassScale` | 8 | Highest mass-aware scale. Must be at least `MinimumMassScale`. |

## Throw

A throw launches the prop only when the last holder throws. If other players are still holding it, throwing just releases that player's grip. Throws are rejected while the holders can't lift the prop.

| Setting | Default | Description |
| --- | --- | --- |
| `MaxThrowSpeedCmPerSecond` | 600 cm/s | Cap on the prop's speed after a throw. |
| `ThrowVelocityMode` | Replace | `Replace` sets the prop's velocity to the throw. `Add` adds the throw to its current velocity. |
| `ThrowDirectionSource` | View | Aim from the pawn's view, or along the holder's grip direction. |
| `ThrowDirectionBias` | 0, 0, 0 | Offset added to the throw direction in the pawn's view axes. |
| `HolderVelocityInheritance` | 0 | Fraction of the thrower's own velocity added to the throw. |
| `ThrowAngularVelocityDegrees` | 0, 0, 0 | Prop-local spin added on throw, in deg/s. |
| `MaxThrowAngularSpeedDegreesPerSecond` | 3600 deg/s | Cap on the prop's spin after a throw. |

## Drop

| Setting | Default | Description |
| --- | --- | --- |
| `DropVelocityPolicy` | Preserve | When a release stops the server from moving the prop, `Preserve` keeps its velocity and `Damp` scales it down. |
| `DropLinearVelocityScale` | 0.5 | Fraction of linear velocity kept in `Damp` mode. 0 to 1. |
| `DropAngularVelocityScale` | 0.5 | Fraction of angular velocity kept in `Damp` mode. 0 to 1. |

## Example: a two-person load

Set the prop's physics mass to **80 kg**, `LiftCapacityPerHolderKg` to **50** and `MaxHolders` to **2**. One player can grip the prop but can't lift it. A second grip brings combined capacity to 100 kg and the prop lifts. If either player lets go, the server stops moving the prop and gravity takes over, while the other grip stays attached.

Lift capacity is a gameplay rule, not the handle's physical strength. Tune the handle settings separately.

## Tuning the feel

- **Stiffness and damping.** More stiffness tracks the target more tightly but can cause harder impacts, oscillation and instability, especially on heavy props. More damping calms oscillation, but too much makes the prop feel sluggish. Test with the masses your game actually uses.
- **Collision.** Keep collision on. Tight spaces and large colliders can resist the handle and cause lag or bouncing. Fix the collision shapes rather than raising validation limits.
- **Network rates.** Lowering `TargetSendRate` or `MaxIntentReceiveRate` reduces network traffic but makes the prop trail further behind its target.
- **Method.** Change one setting at a time, and keep the mass, collision and test route the same between runs. Test under latency with the editor's network emulation as well as without it.

## Changing settings at runtime

Edit settings in the Details panel, or change them during play by calling `ApplySettings` on the server. `ApplySettings` applies the whole set or none of it. When it rejects a change, `OutError` says why. It rejects:

- non-finite values
- reach, speed and rate values of 0 or less
- `ReferenceMassKg`, `MinimumMassScale` or `MaximumMassScale` of 0 or less
- `MaximumMassScale` below `MinimumMassScale`
- `MaxHolders` below the current number of holders

The Details panel enforces only simple minimums, so a value it accepts can still fail these checks. Settings are also validated at BeginPlay, and a component with invalid settings rejects every request with `InvalidConfiguration`.

Changes made with `ApplySettings` apply on the server only and aren't replicated, so clients keep the values set in the editor. Base UI on the replicated holder count (`GetHolderCount`, `OnHoldersChanged`), not on the client's copy of the settings.
