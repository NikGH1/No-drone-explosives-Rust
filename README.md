Readme · NoDroneExplo
Version: 1.0.0
Author: Trash
Game: Rust (Oxide/uMod)
Description
Prevents players from placing explosives or grenades into player-controlled drones.
Blocked Items

Timed Explosive Charge (explosive.timed)
F1 Grenade (grenade.f1)

How It Works
The plugin hooks into two events — item movement and item acceptance — and checks whether the destination container belongs to a drone. If it does and the item is on the blocked list, the action is cancelled and the player receives a chat message.
Installation

Drop NoDroneExplo.cs into your oxide/plugins folder.
The plugin will compile and load automatically.
No configuration file is required.

Localization
The plugin supports Oxide's lang system. The default message can be edited in:
oxide/lang/en/NoDroneExplo.json
KeyDefault MessageBlocked[Drone] You cannot place explosives or grenades inside a drone.
Permissions
None required — the restriction applies to all players.
