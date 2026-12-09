<p align="center">
  <img src="icon.png" alt="Elvenide's Multiplayer QoL" width="128" height="128" />
</p>

# Elvenide's Multiplayer QoL

**Elvenide's Multiplayer QoL** is a multiplayer HUD mod for **Main Sequence** adding native player join/leave alerts and floating 3D overhead player nametags, built with UE4SS Lua.

It is designed to feel native to the base game—matching its exact UI style—and is **100% save-safe and removable** without adding custom items, machines, or save dependencies.

## Getting Started

- **[Getting Started & Installation Guide](docs/get-started.md)**

## Player Join & Leave Alerts

Receive native in-game alerts whenever players (including the host) join or leave the session.

![Player join notification banner](docs/images/player-join-leave-alerts.png)
*Native in-game alert banner notifying when a player joins the session.*

### Features

- Uses Main Sequence's built-in notification banner (the same alert feed used for station low-power warnings and relic fleet alerts).
- Notifies when the host or any remote player connects or disconnects.

## Player Nametags (Online / Offline Status)

Displays floating nametags above all players -- including yourself and offline player bodies -- with a live status indicator.

![Floating player nametag with Online status](docs/images/freecam-and-nametags.png)
*Floating 3D nametag displaying a player's name and green `(Online)` status above their character.*

### Features

- Renders 3D nametags directly above each player's head, rotating cleanly to face the viewing camera.
- Shows each player's nickname and **Green (`Online`)** / **Red (`Offline`)** status.
- Uses camera-relative visibility and a 25 m max viewing distance, so you can see your own and other players' nametags in 3rd-person, Cinematic Freecam, or Spectator Mode without clutter from across the station.

## Credits

**Elvenide's Multiplayer QoL** is created and maintained by Elvenide. This is an unofficial mod and I'm not affiliated with Main Sequence.

> If you have questions or run into issues, feel free to reach out in #modding-guides within the [official Main Sequence Discord server](https://discord.com/invite/uy8w2pTcQE).
