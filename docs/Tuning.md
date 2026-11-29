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
| `LiftCapacityPerHolderKg` | 0 kg | Mass each holder can lift. The server drives the prop only while the holders' combined capacity covers its mass. Set to 0 to disable the check. Otherwise, `MaxHolders` × this value must cover the prop's mass for any grab to be accepted. |
| `TranslationInfluence` | Equal | How holders share control of the prop's position. `Equal` weights everyone the same. `PrimaryWeighted` gives the longest-standing holder extra weight. |
| `RotationInfluence` | Equal | The same choice for rotation. |
| `PrimaryHolderWeight` | 1 | Extra weight for the primary holder in `PrimaryWeighted` modes. Must be greater than 0. |

## Validation

These limits decide what the server accepts from each holder.

| Setting | Default | Description |
| --- | --- | --- |
| `MaxGrabReachCm` | 300 cm | Maximum distance from the pawn's view to the grab point. |
| `MaxIntentReachCm` | 350 cm | Maximum distance from the pawn's view to the requested target and to the physical grip while holding. Must be at least `MaxGrabReachCm`. |
| `MaxIntentReceiveRate` | 60 Hz | Maximum grip-target updates per second the server accepts from each holder. |
| `MaxIntentMoveSpeedCmPerSecond` | 650 cm/s | Maximum grip-target speed relative to the holder's view. Movement of the server's pawn view does not consume this budget. |
| `MaxIntentRotationDegreesPerSecond` | 180 deg/s | Fastest a grip target may rotate. |
| `InputTimeoutSeconds` | 0.75 s | A holder who sends no valid grip target for this long is released. Set it longer than both the server receive interval and the interactor's send interval, with room for frame delays and network jitter. |
| `MaxGripErrorCm` | 250 cm | Maximum distance between the target and the physical grip while the prop is driven. Actual grip reach is checked separately. |
| `SustainedGripErrorSeconds` | 0.35 s | How long excessive grip error or out-of-reach contact can persist before that holder is released. |

## Grip

| Setting | Default | Description |
| --- | --- | --- |
| `GrabTraceChannel` | Visibility | Collision channel for the line-of-sight check from the pawn's view to the grab point. |
| `GripSurfaceToleranceCm` | 20 cm | How far the requested and resolved grip points may be from collision. This is not a socket search radius. |
| `GripAnchorMode` | Surface | `Surface` resolves to collision where the player aimed. `Socket` picks the nearest valid configured socket to that aim point. |
| `GripSocketNames` | empty | Socket names on the prop's mesh. Used in `Socket` mode only. |
| `GripLocalOffset` | 0, 0, 0 | Prop-local offset, in cm, applied after reach, surface and line-of-sight validation. |

## Orientation

| Setting | Default | Description |
| --- | --- | --- |
| `RotationPolicy` | FollowTarget | `FollowTarget` turns the prop with the holders' targets. `PreserveInitial` uses the orientation at the first grip until all holders release, even if the drive stops and restarts. `Free` leaves rotation to physics. |
| `GripRotationOffset` | 0, 0, 0 | Prop-local rotation offset applied to the grip target. |

## Handle

The server moves the prop with a physics handle. These settings control how it feels.

| Setting | Default | Description |
| --- | --- | --- |
| `LinearStiffness` | 7500 | Pull toward the target position; used only with `bSoftLinearConstraint`. |
| `LinearDamping` | 200 | Reduces linear oscillation; used only with `bSoftLinearConstraint`. |
| `AngularStiffness` | 1500 | Pull toward the target orientation; used only with `bSoftAngularConstraint` and non-`Free` rotation. |
| `AngularDamping` | 500 | Reduces angular oscillation; used only with `bSoftAngularConstraint` and non-`Free` rotation. |
| `bSoftLinearConstraint` | true | Use a spring rather than a locked linear constraint. If off, linear gains do not apply. |
| `bSoftAngularConstraint` | true | For non-`Free` rotation, use a spring rather than a locked angular constraint. If off, angular gains do not apply. |
| `bInterpolateHandleTarget` | true | Smooth target changes instead of applying them instantly. |
| `HandleInterpolationSpeed` | 50 per second | Exponential target smoothing rate. Must be positive while `bInterpolateHandleTarget` is enabled. |
| `MaxHandleMoveSpeedCmPerSecond` | 650 cm/s | Maximum target speed relative to the holders' average velocity. |
| `MaxHandleRotationDegreesPerSecond` | 180 deg/s | Fastest the prop's target may rotate. |

The handle uses the stiffness and damping you set without multiplying them by prop mass. Lift capacity is a separate setting.

## Throw

A throw launches the prop only when the last holder throws. If other players are still holding it, throwing just releases that player's grip. Throws are rejected while the holders can't lift the prop.

| Setting | Default | Description |
| --- | --- | --- |
| `ThrowSpeedCmPerSecond` | 600 cm/s | Linear speed at full strength before combining it with existing or inherited velocity. |
| `MaxThrowSpeedCmPerSecond` | 1200 cm/s | Cap on final linear speed after velocity mode, inheritance and any throw hook. |
| `ThrowVelocityMode` | Replace | `Replace` sets the prop's velocity to the throw. `Add` adds the throw to its current velocity. |
| `ThrowDirectionSource` | View | Aim from the pawn's view, or along the holder's grip direction. |
| `ThrowDirectionBias` | 0, 0, 0 | Offset added to the throw direction in the pawn's view axes. |
| `HolderVelocityInheritance` | 0 | Fraction of the thrower's own velocity added to the throw. |
| `ThrowAngularVelocityDegrees` | 0, 0, 0 | Prop-local spin added on throw, in deg/s. |
| `MaxThrowAngularSpeedDegreesPerSecond` | 3600 deg/s | Cap on the prop's spin after a throw. |

To make throws stronger, raise `ThrowSpeedCmPerSecond`. To let momentum or inherited player velocity increase the result, set the final cap above the base throw speed.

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
- **Collision.** Keep collision on. The carry target sweeps the prop's collision and can slide along blockers. The holders' pawns are ignored by that target query only; they can still collide with the physical prop. Fix the collision shapes rather than raising validation limits.
- **Network rates.** Lowering `TargetSendRate` or `MaxIntentReceiveRate` reduces network traffic but makes the prop trail further behind its target.
- **Method.** Change one setting at a time, and keep the mass, collision and test route the same between runs. Test under latency with the editor's network emulation as well as without it.

## Changing settings at runtime

Edit settings in the Details panel, or change them during play by calling `ApplySettings` on the server. `ApplySettings` applies the whole set or none of it. When it rejects a change, `OutError` says why. It rejects:

- non-finite values
- out-of-range values, including nonpositive reach or intent rate and zero interpolation rate while smoothing is enabled
- intent reach below grab reach or a timeout no longer than the send or receive interval
- a lift setting that leaves an active prop too heavy for its maximum holder count
- `MaxHolders` below the current number of holders

Before play, run Unreal's data validation on the authored actor. During play, authoritative Details edits use the same validation as `ApplySettings`; rejected edits revert to the active values. BeginPlay also validates authored settings. Grabs fail with `InvalidConfiguration` if the prop can never be lifted or the interactor's send interval is incompatible with the timeout.

Changes made with `ApplySettings` apply on the server only and aren't replicated, so clients keep the values set in the editor. Base UI on the replicated holder count (`GetHolderCount`, `OnHoldersChanged`), not on the client's copy of the settings.
