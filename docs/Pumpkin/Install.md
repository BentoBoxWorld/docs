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

4. Download **one** of these files and put it in the server's `plugins` folder:

    | File | Contains |
    | --- | --- |
    | `bentobox-oneblock.wasm` | AOneBlock, with Level, Challenges, Warps and InvSwitcher |
    | `bentobox-bskyblock.wasm` | BSkyBlock, with Level, Challenges, Warps and InvSwitcher |
    | `bentobox-acidisland.wasm` | AcidIsland, with Level, Challenges, Warps and InvSwitcher |
    | `bentobox.wasm` | All three game modes, with Level, Challenges, Warps and InvSwitcher |

    The single game mode files are on [Pumpkin's plugin marketplace](https://market.pumpkinmc.org) and the [releases page](https://github.com/BentoBoxWorld/BentoBox-rs/releases). `bentobox.wasm` is only on the releases page, because it is over the marketplace's 5 MB limit. Pumpkin has no command to install plugins, so download the file and copy it into `plugins` yourself.

    !!! warning "Install only one file"
        All four files are called `bentobox` inside, so Pumpkin loads only the first one and refuses the others ("another file declares the same name"). To run more than one game mode on a server, use `bentobox.wasm`.

5. Start the server. When it asks, allow the plugin to write to its data folder.
6. Join and type `/ob`, `/island` or `/ai`.

You should be good to go!

!!! tip "Skip the question at start-up"
    To let the plugin write its files without asking at the console each time, add this to `pumpkin.toml`:

    ```toml
    [plugins.overrides.bentobox]
    allowed_permissions = ["fs.write.data"]
    ```

## Changing files

All the files keep their data in the same place, `plugins/data/bentobox/`. You can change from one to another, for example from `bentobox-oneblock.wasm` to `bentobox.wasm` to add BSkyBlock, and keep your islands. Stop the server, swap the file and start it again.

There is no addons folder: the addons are inside the plugin file, and there is no setting to turn one off.

??? tip "Running Pumpkin on Linux"
    - The nightly `pumpkin-ARM64-Linux` build needs glibc 2.43, so it won't start on older distributions such as RHEL 9 or Oracle Linux 9 (glibc 2.34).
    - The nightly `-musl` build is older and refuses the plugin with "built against an unsupported version of the API".

    One way around both is to run the glibc build in a newer distribution's container, for example with Podman and Fedora 44:

    ```bash
    podman run -it --rm -p 25565:25565 -v ~/pumpkin:/srv:Z -w /srv registry.fedoraproject.org/fedora:44 ./pumpkin
    ```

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
