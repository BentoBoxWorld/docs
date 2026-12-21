# BentoBox for Pumpkin

BentoBox runs on two kinds of server:

- **Paper** (and Spigot-based servers). This is the BentoBox most of these docs describe: a Java plugin with addons as separate jars.
- **[Pumpkin](https://pumpkinmc.org)**, the Minecraft server written in Rust. **BentoBox for Pumpkin** ([BentoBox-rs](https://github.com/BentoBoxWorld/BentoBox-rs)) is one plugin file that holds a game mode, or all of them, together with the addons.

The game is the same on both. Players use the same commands and menus. Phase files, blueprints, challenges, menu layouts and translations use the same formats, so the rest of these docs apply to Pumpkin as well. Where a page doesn't apply, it says so at the top.

!!! warning "Pumpkin is young, and so is this plugin"
    BentoBox for Pumpkin is new, and Pumpkin itself changes quickly. Take backups, and [report what breaks](https://github.com/BentoBoxWorld/BentoBox-rs/issues).

## Paper or Pumpkin?

| | Paper | Pumpkin |
| --- | --- | --- |
| What you install | BentoBox jar, plus a jar for each game mode and addon in `plugins/BentoBox/addons/` | One `.wasm` file in `plugins/`, for one game mode or all three, with the addons inside. No addons folder. |
| Where to get it | [download.bentobox.world](https://download.bentobox.world), Hangar, Modrinth, GitHub | [Pumpkin marketplace](https://market.pumpkinmc.org), GitHub |
| Game modes and addons | All of them | AOneBlock, BSkyBlock and AcidIsland, plus Level, Challenges, Warps and InvSwitcher (see below) |
| Settings | `config.yml` (YAML) for each addon | `config.toml` (TOML) for each game, in `plugins/data/bentobox/` |
| Database | YAML, JSON, MySQL, MariaDB, PostgreSQL, MongoDB, SQLite | JSON files |
| Permissions | `bskyblock.island.team.invite` | `bentobox:bskyblock.island.team.invite` |
| Placeholders | Through PlaceholderAPI, in any plugin | Only in BentoBox's own messages, menus and signs |
| Other plugins | Vault, PlaceholderAPI, Multiverse and others | None yet |

Choose **Paper** if you need a game mode or addon that isn't on Pumpkin yet, or other plugins alongside BentoBox. Choose **Pumpkin** if you want a fast, lightweight server and the game modes it has are enough for you.

## What runs on Pumpkin

{{ platform_matrix() }}

Game modes and addons not in this table are Paper only for now. The [roadmap](https://github.com/BentoBoxWorld/BentoBox-rs/blob/main/ROADMAP.md) shows what is coming next.

## Next steps

- [Install on Pumpkin](Install.md)
- [What's different on Pumpkin](Differences.md): files, settings, permissions and placeholders
- [Known issues](https://github.com/BentoBoxWorld/BentoBox-rs/blob/main/docs/known-issues.md)
