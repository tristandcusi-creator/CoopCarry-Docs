# CoopCarry

CoopCarry is an Unreal Engine plugin for carrying physics objects together in multiplayer. Each player grabs their own point on the same prop, and the server checks every request and moves the prop. Your project keeps its own pawns, input, camera, animation and sessions.

These docs cover **CoopCarry 0.1.0** on **Unreal Engine 5.8, Win64**.

**New here?** Start with the [quick start](docs/quick-start.md). It installs the plugin and sets up a prop that takes two players to lift.

| Guide | Covers |
| --- | --- |
| [Quick start](docs/quick-start.md) | Installing, setting up a prop and a pawn, and the included demo map. |
| [Blueprint and C++ API](docs/BlueprintAPI.md) | Functions, events, result codes, and hooks for your own game rules. |
| [Tuning](docs/Tuning.md) | Every setting and its default: reach, holders, lift capacity, grips, rotation, throws and handle feel. |
| [Networking and testing](docs/networking.md) | What the server owns, replication setup, and how to test each server type. |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for rejected grabs, props that won't lift, dropped grips and client jitter. |

## Requirements

- Unreal Engine 5.8 on Windows (Win64). Tested on 5.8.4.
- Blueprint and C++ projects are both supported. CoopCarry ships as C++ source, so packaging a project that uses it needs a C++ toolchain set up for Unreal, even if your game is Blueprint-only.
