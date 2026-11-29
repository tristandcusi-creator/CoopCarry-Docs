# Troubleshooting

Start by binding `OnRequestResult` and printing `Result`. Each result code is explained in the [API reference](BlueprintAPI.md#request-results).

## Grab input does nothing

- **No result arrives:** check that the pawn has a Coop Interactor Component and that you call `RequestGrab` on the player's own pawn. The returned ID only identifies the request; it doesn't mean the grab worked.
- **`InvalidOwner`:** the interactor must be on a replicated pawn possessed by the requesting player.
- **`InvalidTarget`:** check the [prop requirements](quick-start.md#2-set-up-the-prop): Replicates, Replicate Movement, a Movable simulating root, and one Coop Carry Component. Also check that the mass is within `MinimumBodyMassKg` and `MaximumBodyMassKg`.
- **`OutOfRange`:** the grab point is beyond `MaxGrabReachCm`, or more than `GripSurfaceToleranceCm` from the prop's collision. Trace against the prop's collision, not a larger visual mesh.
- **`Obstructed`:** something blocks the `GrabTraceChannel` trace between the pawn's view and the grab point. Check what that channel hits before widening any limits.
- **`RateLimited`:** usually means requests are sent every frame instead of once per button press.

## The grip attaches but the prop stays down

Check the holder count and `CarryState.bIsDriving` separately. The server moves the prop only while the holders' combined `LiftCapacityPerHolderKg` covers its mass. Check the root body's physics mass (including any mass override), `MaxHolders`, and `LiftCapacityPerHolderKg`. The [two-player example](quick-start.md#4-make-the-prop-need-two-players) is a known-good setup to compare against.

## A player gets dropped while holding

- **`SetGripTarget` stopped:** a holder who sends no valid target for `InputTimeoutSeconds` is released. Keep calling it every frame while `GetGripEpoch()` is above 0.
- **Grip pulled too far:** if the actual grip is beyond `MaxIntentReachCm` from the pawn's view, or the driven prop falls more than `MaxGripErrorCm` behind its target, the holder is released after `SustainedGripErrorSeconds`. Check for geometry blocking the prop.
- **Target out of bounds:** targets beyond `MaxIntentReachCm` are rejected. The server rate-limits translation relative to the holder's view and limits rotation separately.

## Throw does nothing

- **`Disabled`:** `bAllowThrow` is off, or the holders can't lift the prop (`bIsDriving` is false).
- **Prop doesn't fly:** the prop is launched only when the last holder throws. While others are still holding, a throw just releases that player.
- **Weak throw:** check `ThrowSpeedCmPerSecond`, the final cap `MaxThrowSpeedCmPerSecond`, and the `ThrowStrength` you pass (0 to 1).

## The client jitters or rotates backwards

First compare the server's motion with the client's. Make sure exactly one place calls `SetGripTarget`, and that no client code also moves the prop's root. Test contact, free movement and packet loss as separate cases. If the server turns smoothly but clients step backwards, see the rotation correction setting in [Networking and testing](networking.md#project-setup).

## Every request returns `InvalidConfiguration`

Check the settings error at BeginPlay or call `ApplySettings` on the server and read `OutError`. For failed grabs, also check that the maximum holder count can lift the body and that the interactor's send interval is shorter than `InputTimeoutSeconds`. See [Changing settings at runtime](Tuning.md#changing-settings-at-runtime).

## Runtime settings changes don't show on clients

`ApplySettings` changes the server only. Clients keep the values set in the editor. Drive UI from replicated state (`GetHolderCount`, `OnHoldersChanged`), not from the client's settings.

## A host works locally, but another machine can't join

Check your project's session discovery, net driver, host address, firewall and NAT. CoopCarry doesn't configure any of these, and testing in the editor on one machine doesn't test a cross-machine connection.

## Removing the plugin

Remove the CoopCarry components and asset references from your Blueprints and placed actors first, then disable or remove the plugin.

## Reporting a problem

Include the plugin version, Unreal Engine version, platform, server type, the prop's mass and settings, the request results you received, exact steps to reproduce, and the measured round-trip time and packet loss if the problem is network-related.
