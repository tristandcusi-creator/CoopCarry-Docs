# Quick start

This guide adds CoopCarry to an existing multiplayer project and sets up one prop that needs two players to lift.

## 1. Install the plugin

Install it one of two ways, and keep only one copy installed:

- **From Fab:** in the Epic Games Launcher, open your Fab Library, find CoopCarry and choose **Install to Engine** for UE 5.8.
- **Into your project:** extract the plugin ZIP so that `YourProject/Plugins/CoopCarry/CoopCarry.uplugin` exists.

Open your project, enable **CoopCarry** under **Edit > Plugins**, and restart the editor.

## 2. Set up the prop

1. On the prop actor, enable **Replicates** and **Replicate Movement**.
2. Make the root component a primitive (for example a Static Mesh) with **Mobility** set to Movable, **Simulate Physics** on, and collision set to **Query and Physics**.
3. Add one **Coop Carry Component**. Each actor can have only one.

## 3. Set up the player pawn

The pawn must replicate and be possessed by the player who grabs. Keep your own camera, input and animation.

1. Add a **Coop Interactor Component** to the pawn.
2. On BeginPlay, bind the interactor's **On Request Result** and **On Grip Changed** events.
3. **Grab:** on your grab input, line trace from the camera. If the hit actor has a Coop Carry Component, call **Request Grab** with that component and the hit location.
4. **Hold:** while **Get Grip Epoch** is above 0, call **Set Grip Target** every frame with the world location and rotation the grip should move to, typically a point in front of the camera. Call it from one place only, such as Tick.
5. **Release:** call **Request Release**. To throw instead, set **Throw** to true and **Throw Strength** between 0 and 1.
6. **Feedback:** use the carry component's **On Holders Changed** event and `CarryState.bIsDriving` for animation and UI. A player can be attached to a prop that isn't lifting yet.

**Request Grab** and **Request Release** return a request ID, not a success flag. The outcome arrives in **On Request Result** with the same ID, and only `Accepted` means the request worked. On a listen-server host, the result can arrive before the call returns, so bind the event first. See [request results](BlueprintAPI.md#request-results).

## 4. Make the prop need two players

1. Set the prop's physics mass to **50 kg** (**Mass (kg)** override on the root).
2. In the Coop Carry Component's **Settings**, set `MaxHolders` to **2** and `LiftCapacityPerHolderKg` to **30**.
3. In the **Play** menu, set **Number of Players** to 2 and **Net Mode** to **Play As Listen Server**, then play.

One player can grab the prop, but it stays down: 30 kg of capacity can't lift 50 kg. When the second player grabs, combined capacity reaches 60 kg and the prop lifts. If either player lets go, the server stops moving it and physics takes over. The other player's grip stays attached.


Next: [Blueprint and C++ API](BlueprintAPI.md) · [Tuning](Tuning.md) · [Networking and testing](networking.md)
