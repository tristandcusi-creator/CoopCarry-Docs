# Networking and testing

## Test multiplayer in the packaged demo

If your standalone demo includes `Host Game.bat` and `Join Game.bat`, use those instead of the PowerShell commands below. Leave the host address blank to join from the same PC. If the controls bar shows **X Settings**, press **X** to edit the sofa and shared player settings live. Both players see accepted changes; stale edits to the same setting are rejected. The X panel is not part of the Fab plugin.

Extract `CoopCarry-Demo-Win64.zip` on each Windows PC. Open PowerShell in the folder that contains `CoopCarryLab.exe`. Neither player needs Unreal Editor or the plugin installed.

1. **Host:** start the demo and wait for the map to load. Keep it running.
   ```powershell
   .\CoopCarryLab.exe -CoopCarryHost
   ```
2. **Second player, same LAN:** replace `192.168.1.42` with the host PC’s LAN IPv4 address (run `ipconfig` on the host to find it).
   ```powershell
   .\CoopCarryLab.exe -CoopCarryJoin=192.168.1.42:7777
   ```
   **Testing on one PC instead?** Open a second PowerShell window in the same folder and join over loopback:
   ```powershell
   .\CoopCarryLab.exe -CoopCarryJoin=127.0.0.1:7777
   ```
3. **Try the lift:** stand at opposite ends of the sofa. Aim at it and left-click with one player first: the grip attaches, but the sofa stays down. Left-click with the second player and move together. Right-click to release.

**Test coverage:** a host and a second game instance joined on one Windows PC using this ZIP. Separate-PC LAN and internet play have not been verified with this build.

## Who owns what

CoopCarry runs on your project's existing sessions and net driver.

- **The server** accepts or rejects grabs and releases, tracks who is holding each prop, and moves the prop with a single physics handle.
- **Clients** send requests and grip targets, and see the results through replication. Grip targets are sent unreliably at a limited rate, and the server validates each one. A client can't set the prop's position directly.
- **Old or replayed input** is rejected, because each grip has its own server-assigned ID (its epoch).

Only the server drives the prop. Clients use Unreal's physics replication and don't predict the effect of their grip input on the prop. If you want immediate local hand or animation feedback, implement it in your project.

## Project setup

- **Props and pawns:** set them up as described in the [quick start](quick-start.md#2-set-up-the-prop).
- **Physics replication:** the demo uses the default physics replication mode.
- **Rotation correction:** if clients see a held prop step backwards while the server turns it smoothly, add this to `Config/DefaultEngine.ini`:

  ```ini
  [/Script/Engine.PhysicsSettings]
  PhysicErrorCorrection=(AngleLerp=0.0)
  ```

  The demo project uses this setting. It affects every replicated physics object in your project, so retest your other physics actors after adding it. Angular-velocity correction stays on. The plugin doesn't change this setting for you.

## What to test

Run each server type you plan to ship:

| Server type | How to test it |
| --- | --- |
| Listen server, editor | Play with two players as a listen server. Swap who grabs first, and check that both players see the same holders and releases. |
| Dedicated server, editor | Set **Net Mode** to **Play As Client** with two players, so the editor runs a dedicated server. Watch the server's movement separately from the clients'. |
| Dedicated server, packaged | Build your server and game targets, launch the real server executable, connect two clients and repeat the checks below. Playing in the editor doesn't test this. |
| Across machines | Use your real transport, firewall and session setup. Test with realistic latency and packet loss, on real hardware, with as many held props as your game needs. |

For each server type, check that:

- one grip attaches to a prop that's too heavy for one player, without lifting it
- two grips lift the prop and can steer it while it touches the world
- the prop stops being driven when a holder lets go and capacity drops below its mass
- a player can grab again after letting go
- disconnecting or destroying the prop clears its grips
- a player who joins late sees the current holders
- no client ends up driving the prop itself

Record the build, engine version, OS, server type, result, round-trip time and packet loss for each run. Judge the server's contact behavior and the client's corrections separately.

Engine references: [Epic's multiplayer play-in-editor guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/play-in-editor-multiplayer-options-in-unreal-engine) · [Epic's dedicated server guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine)

See also: [Blueprint and C++ API](BlueprintAPI.md)
