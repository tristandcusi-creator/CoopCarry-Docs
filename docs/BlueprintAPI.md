# Blueprint and C++ API

CoopCarry adds two components, both listed under **Coop Carry**:

- **Coop Interactor Component** (`UCoopInteractorComponent`) goes on each player pawn. It sends grab, release and grip-target requests and reports the results.
- **Coop Carry Component** (`UCoopCarryComponent`) goes on each carryable prop. It holds the prop's settings and the replicated list of who is holding it.

Distances are in centimeters, angles in degrees and mass in kilograms. To use the API from C++, add `"CoopCarry"` to your module's `PublicDependencyModuleNames`.

## Coop Interactor Component

### Functions

| Function | Description |
| --- | --- |
| `int32 RequestGrab(UCoopCarryComponent* Carry, FVector WorldGrip)` | Asks the server to grab `Carry` at a world-space point, usually a trace hit location. Returns a request ID. |
| `void SetGripTarget(FVector Target, FRotator Rotation)` | Sets the world-space location and rotation this player's grip should move to. Call it every frame while holding, from one place only. Updates are sent at `TargetSendRate`. |
| `int32 RequestRelease(bool bThrow = false, float ThrowStrength = 0.5f)` | Asks the server to drop the prop, or to throw it with a strength from 0 to 1. Returns a request ID. |
| `UCoopCarryComponent* GetActiveCarry() const` | The prop this player is holding. Can be null for a moment while the reference replicates, even though the grip is active. |
| `int32 GetGripEpoch() const` | The server-assigned ID of this player's current grip. 0 means no grip. Use `GetGripEpoch() > 0` to check whether the player is holding something. |

### Events

| Event | Fires when |
| --- | --- |
| `OnRequestResult(int32 RequestId, ECoopCarryResult Result, UCoopCarryComponent* Carry)` | The server answers a grab or release request. `RequestId` matches the value the request returned. |
| `OnGripChanged(UCoopCarryComponent* Carry, int32 Epoch)` | This player's grip starts, ends or rebinds. `Epoch` 0 means the grip ended. A null `Carry` with a positive `Epoch` means the prop isn't resolved on this client yet; the grip has not been released. |

### Settings

These are edited in the pawn's component defaults.

| Setting | Default | Description |
| --- | --- | --- |
| `DiscreteRequestRate` | 10 per second | How many grab and release requests the server accepts per second from this player. Minimum 0.1. |
| `DiscreteRequestBurst` | 10 | Requests allowed in a quick burst before rate limiting applies. Minimum 1. |
| `TargetSendRate` | 30 Hz | How often grip-target updates are sent to the server. Minimum 1. The send interval must be shorter than the prop's `InputTimeoutSeconds`. |

## Request results

`RequestGrab` and `RequestRelease` return a request ID immediately. The result arrives later in `OnRequestResult` with the same ID. Only `Accepted` means the request worked, so don't show success before it arrives. On a listen-server host, `OnRequestResult` can fire during the call, before it returns.

If the player releases before the grab result arrives, queue the release and send it after `Accepted`. Cancel it if the grab is rejected. The demo pawn works this way.

| `ECoopCarryResult` | Returned when |
| --- | --- |
| `Accepted` | The server accepted the request. |
| `InvalidOwner` | The interactor isn't on a pawn possessed by a player, or possession changed during the request. |
| `InvalidTarget` | The prop isn't a valid carry target. See [the prop requirements](quick-start.md#2-set-up-the-prop), and check that its mass is within `MinimumBodyMassKg` and `MaximumBodyMassKg`. Also returned when `ResolveGrip` returns false. |
| `OutOfRange` | The grab point is farther than `MaxGrabReachCm` from the pawn's view, or farther than `GripSurfaceToleranceCm` from the prop's collision. |
| `Obstructed` | A trace on `GrabTraceChannel` from the pawn's view to the grab point hit something other than the prop. |
| `Full` | The prop already has `MaxHolders` holders. |
| `AlreadyHolding` | This player is already holding a prop. |
| `InvalidIntent` | The request contained invalid values, such as a non-finite location or a throw strength outside 0–1. |
| `StaleIntent` | The request is out of date: it refers to an earlier grip, or a grab arrived while this player's previous grip was still active. |
| `RateLimited` | The player sent requests faster than `DiscreteRequestRate` and `DiscreteRequestBurst` allow. |
| `NotHolding` | A release was requested, but this player has no grip on that prop. |
| `Disabled` | Grabbing (`bAllowGrab`) or throwing (`bAllowThrow`) is turned off, or a throw was requested while the holders can't lift the prop. |
| `RejectedByGame` | Your `CanGrab` or `ResolveThrow` override returned false. |
| `InvalidConfiguration` | The prop's carry settings are invalid, the configured holder capacity can never lift the prop, or this pawn's send interval is too long for the prop's input timeout. See [Tuning](Tuning.md#changing-settings-at-runtime). |

## Coop Carry Component

### State

`CarryState` is a replicated, read-only `FCoopCarryState`:

| Field | Description |
| --- | --- |
| `Grips` | One `FCoopCarryGrip` per holder: `Holder` (the pawn), `LocalAnchor` (the grip point in the prop's local space) and `Epoch`. |
| `bIsDriving` | True while the server is moving the prop. False when holders are attached but their combined lift capacity is below the prop's mass. |
| `Revision` | Changes every time the state changes. Compare it for inequality only, because it wraps around. |

Use `bIsDriving` to pick between a strain animation and a carry animation. The holder count alone can't tell them apart.

### Functions

| Function | Description |
| --- | --- |
| `int32 GetHolderCount() const` | Number of players holding the prop. |
| `APawn* GetHolderAt(int32 Index) const` | The holder at `Index`, or null if the index is invalid. |
| `bool IsHeldBy(APawn* Pawn) const` | Whether `Pawn` is holding the prop. |
| `bool GetGripAnchor(APawn* Pawn, FVector& OutLocalAnchor) const` | If `Pawn` has a grip, writes its prop-local grip point and returns true. |
| `bool ApplySettings(const FCoopCarrySettings& NewSettings, FString& OutError)` | Server only. Validates and applies new settings. See [Tuning](Tuning.md#changing-settings-at-runtime). |

### Events

| Event | Fires when |
| --- | --- |
| `OnHoldersChanged(const FCoopCarryState& State)` | A holder joins or leaves, or `bIsDriving` changes. |

### Settings

`Settings` is an `FCoopCarrySettings`, editable per prop instance in the Details panel. All fields and defaults are listed in [Tuning](Tuning.md).

## Hooks for game rules

The carry component has three server-side hooks (`BlueprintNativeEvent`):

| Hook | Use it to |
| --- | --- |
| `bool CanGrab(UCoopInteractorComponent* Interactor) const` | Refuse a grab for game reasons, such as team or inventory. Return false to reject with `RejectedByGame`. The default allows the grab. |
| `bool ResolveGrip(UCoopInteractorComponent* Interactor, const FVector& RequestedGrip, FTransform& OutGrip) const` | Choose a world-space grip for a requested point, for example to snap to a handle. Return false to reject with `InvalidTarget`. The default uses `GripAnchorMode`, `GripSocketNames` and `GripRotationOffset`. |
| `bool ResolveThrow(UCoopInteractorComponent* Interactor, float Strength, FVector& OutLinearVelocity, FVector& OutAngularVelocityDegrees) const` | Choose the throw velocity. Return false to reject with `RejectedByGame`. The default uses the throw settings. |

An override replaces the default behavior unless it calls the parent implementation. The server still checks resolved grips for reach, surface proximity and line of sight before applying `GripLocalOffset`, and caps throw velocities by `MaxThrowSpeedCmPerSecond` and `MaxThrowAngularSpeedDegreesPerSecond`.

To override the hooks, subclass `UCoopCarryComponent` in C++. To let designers override them in Blueprint, mark your subclass `Blueprintable` and create a Blueprint from it:

```cpp
UCLASS(Blueprintable, ClassGroup=(CoopCarry), meta=(BlueprintSpawnableComponent))
class UMyCarryComponent : public UCoopCarryComponent
{
    GENERATED_BODY()

public:
    virtual bool CanGrab_Implementation(UCoopInteractorComponent* Interactor) const override;
};
```

Input, camera, animation, inventory and sessions stay in your project. For what the server and clients each own, see [Networking and testing](networking.md#who-owns-what).
