# Firestorm AMP Template

A [CubeCoders AMP](https://cubecoders.com/AMP) template for the dedicated server of **Firestorm** by [Totem Arts](https://totemarts.games/games/firestorm/).

Firestorm runs on the same UDK engine as Renegade X, so this template is based on the official
[Renegade X template](https://github.com/CubeCoders/AMPTemplates) and adapted for Firestorm.

## What it does

- Installs and updates the server with the official Totem Arts patcher (`tapatcher`), product `tsserver`
  (the "Firestorm Server" entry in the Totem Arts launcher, currently Release 1.0.1253).
- Runs `Binaries/Win64/UDK.exe server <map>` natively on Windows, or under Wine + Xvfb on Linux
  (the `cubecoders/ampbase:wine-stable` container is recommended on Linux).
- Starts the server once after install so the `UDK*.ini` files are generated, then stops it.
- Exposes the common settings from `UDKGame.ini`, `UDKRenegadeX.ini`, `UDKEngine.ini`, `UDKXSettings.ini`
  and `UDKPurchaseSystem.ini` in AMP's UI, including Firestorm's own `TS_Game` and Conquest settings
  (team mode, map vote time, auto balance, ticket goal, outpost timers).
- Tracks player joins, leaves and chat from `UDKGame/Logs/Launch.log`.

## Files

| File | Purpose |
|---|---|
| `firestorm.kvp` | Main template definition |
| `firestormconfig.json` | Settings shown in the AMP UI |
| `firestormmetaconfig.json` | INI files AMP manages |
| `firestormports.json` | Ports (7777, UDP game and TCP RCON) |
| `firestormupdates.json` | Install/update stages |

## Using it in AMP

1. In AMP, open **Configuration > Instance Deployment > Configuration Repositories**.
2. Add `LanOps/Firestorm-AMP` (the repository has to be public for AMP to fetch it).
3. Click **Fetch Latest**, then create a new instance and pick **Firestorm**.
4. Forward port **7777** (UDP and TCP) to the host.

## Maps

All maps shipped with the server are Conquest (`CQ-`) maps:
`CQ-Fissure`, `CQ-FiringRange`, `CQ-Pharaoh`, `CQ-Phoenix`, `CQ-Rift`, `CQ-ScrinSite`,
`CQ-Snofall`, `CQ-StormPoint`, `CQ-Wasteland`.
The map rotation is `GameSpecificMapCycles` for `TS_Game_Conquest` in `UDKGame.ini`.

## Notes

- RCON uses the game port by default (`RconPort=-1`). The admin password is a random GUID on first install.
- Log line formats are inherited from Renegade X's `Rx_` log, which Firestorm still uses.
- See the [Renegade X server wiki](https://wiki.totemarts.games/wiki/Server) for general UDK server options.
