# Install on Pumpkin

This page installs BentoBox on a [Pumpkin](https://pumpkinmc.org) server. For Paper, see [How To Install](../BentoBox/Install-Bentobox.md).

## What you need

- A Pumpkin **nightly** build from 17 December 2026 or later.
- The Minecraft version that build supports (26.4.1 at the time of writing).

!!! warning
    Don't use the Pumpkin 0.3.0 release: islands look dark on it.

## Install

1. Take a backup of your server.
2. Start Pumpkin once so that it writes `pumpkin.toml`, then stop it.
3. In `pumpkin.toml`, change these two settings:

    ```toml
    spawn_protection = 0
    allow_flight = true
    ```

    Without `spawn_protection = 0`, players may be unable to break blocks on the first island, because Pumpkin protects the middle of every overworld, the game worlds included. Without `allow_flight = true`, players can be kicked for flying when they fall into the void.

4. Download **one** of these files from the [releases page](https://github.com/BentoBoxWorld/BentoBox-rs/releases) and put it in the server's `plugins` folder:

    | File | Contains |
    | --- | --- |
    | `bentobox.wasm` | AOneBlock, BSkyBlock and AcidIsland, with all the addons |
    | `bentobox-oneblock.wasm` | AOneBlock only, no addons |
    | `bentobox-bskyblock.wasm` | BSkyBlock only, no addons |
    | `bentobox-acidisland.wasm` | AcidIsland only, no addons |

    Install only one file. The smaller ones are for servers that want a single game mode.

5. Start the server. When it asks, allow the plugin to write to its data folder.
6. Join and type `/ob`, `/island` or `/ai`.

You should be good to go!

!!! tip "Skip the question at start-up"
    To let the plugin write its files without asking at the console each time, add this to `pumpkin.toml`:

    ```toml
    [plugins.overrides.bentobox]
    allowed_permissions = ["fs.write.data"]
    ```

## Turning game modes and addons off

There is no addons folder: everything is in the one file, and there is no setting to turn a part off. If you want only one game mode, install its single game mode file instead of `bentobox.wasm`.

## Commands

| Game mode | Player command | Admin command |
| --- | --- | --- |
| [AOneBlock](../gamemodes/AOneBlock/index.md) | `/ob`, `/oneblock` | `/oba` |
| [BSkyBlock](../gamemodes/BSkyBlock/index.md) | `/island`, `/is`, `/skyblock`, `/sb` | `/bsbadmin`, `/bsb` |
| [AcidIsland](../gamemodes/AcidIsland/index.md) | `/ai` | `/acid` |

Add `help` to see a game's commands, for example `/ob help` or `/oba help`. `/bentobox version` (or `/bbox`) shows the server, worlds and addons that are running.

## Updating

Stop the server, replace the `.wasm` file with the new one, and start it again. Read the release notes first: they mark changes to settings and locale files.

Back up the world before you update Pumpkin to a new Minecraft version. Pumpkin refuses advancement files written for an older version, so they can be lost.

## Next steps

- [What's different on Pumpkin](Differences.md): where the files are, and how settings, permissions and placeholders work
- [Your First 30 Minutes](../BentoBox/First-Steps.md): most of it applies to Pumpkin too
