# What's different on Pumpkin

BentoBox for Pumpkin follows BentoBox for Paper: same commands, menus, protection settings and file formats for phases, blueprints, challenges, menus and translations. This page lists what is different, so you can read the rest of these docs with it in mind.

## Files and settings

Everything is in `plugins/data/bentobox/` and is written there the first time the server starts:

| Path | What it is |
| --- | --- |
| `<game>/config.toml` | A game mode's settings, with a comment over each. `<game>` is `oneblock`, `bskyblock` or `acidisland`. |
| `<game>/blueprints/` | Its starter islands and bundles |
| `oneblock/` | Also AOneBlock's phase files |
| `level/`, `warps/`, `challenges/`, `invswitcher/` | The addons' settings |
| `panels/`, `<game>/panels/` | Menu layouts |
| `locales/` | Every message, in each language |
| `database/` | Islands and players, as JSON. Each game mode has its own folder. |

Game mode settings are in **TOML**, not YAML, but the setting names are the same as in the `config.yml` files described on the game mode pages. The settings for an island world are in the `[world]` section. For example, BSkyBlock's `island.reset.reset-limit` is written like this:

=== "Paper (config.yml)"

    ```yaml
    island:
      reset:
        reset-limit: -1
    ```

=== "Pumpkin (config.toml)"

    ```toml
    [world]
    reset-limit = -1
    ```

Each setting has a comment over it in `config.toml`, so check the file itself for the exact name.

After editing a file, use the admin command `reload`, for example `/oba reload`. If a file has a mistake, the error is reported and the old settings stay in use. World names, command names, and whether there is a nether or end change only when the server restarts.

!!! note
    - Settings changed in the admin settings menu are saved in the database and win over the config file afterwards.
    - An island keeps only the settings its owner changed. A new default you set reaches every island that has not changed that setting.
    - Comments you add to a `config.toml` are lost when the plugin updates the file.

## Moving from Paper

You can copy these files from a Paper server and use them as they are:

- AOneBlock phase files
- Blueprints (`.blueprint`, and the older `.blu`) and bundle `.json` files
- Challenges exported from the Challenges addon
- Menu layouts (panels)
- Locale files

Islands and players don't move over. Players start again on Pumpkin.

## Permissions

Permissions have `bentobox:` in front:

=== "Paper"

    ```
    bskyblock.island.team.invite
    ```

=== "Pumpkin"

    ```
    bentobox:bskyblock.island.team.invite
    ```

The rest of the name is the same as in the permission lists on each game mode page. Player commands are allowed by default, and admin commands need operator level 2. Operators of level 2 have all the bypass permissions.

Permissions that end in a number work as on Paper and are read from the island owner:

| Permission | Limit |
| --- | --- |
| `<game>.team.maxsize.N` | Team size, owner included |
| `<game>.coop.maxsize.N` | Coop players |
| `<game>.trust.maxsize.N` | Trusted players |
| `<game>.island.maxhomes.N` | Homes |
| `<game>.island.range.N` | Protected range |

Pumpkin can't list a player's permissions, so only numbers up to 100 are checked (for ranges, up to the distance between islands). A wildcard such as `team.maxsize.*` doesn't count.

## Placeholders

There is no PlaceholderAPI on Pumpkin, so other plugins can't use BentoBox's placeholders. They still work inside BentoBox: in locale messages, menu templates, holograms, the commands a game mode runs (such as AOneBlock phase commands) and the welcome sign of a new island.

They are written the same way as on Paper, for example `%oneblock_island_name%` or `%bskyblock_resets_left%`. Use the admin command `placeholders [player]` to see them. The full list is in [BentoBox-rs's placeholder page](https://github.com/BentoBoxWorld/BentoBox-rs/blob/main/docs/placeholders.md). Visitor lists and counts, and most of the addons' placeholders, aren't there yet.

## Messages

Messages use [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/), and the older `&` colour codes work too. Players see the language their game mode is set to, or English. The `language` command isn't there yet.

## Nether and end

An island's nether and end parts are built the first time someone goes through a portal, not when the island is made. Portals are not yet made where a player arrives.

## Known issues

Some things are missing because Pumpkin doesn't offer them to plugins yet, and some are still to do. Among them:

- Some protection settings, and choosing which rank may use a command
- The `purge` admin commands
- The bundle editor menu (edit the bundle `.json` files instead)
- Team challenges, and anything that needs money

See the full [known issues list](https://github.com/BentoBoxWorld/BentoBox-rs/blob/main/docs/known-issues.md) and the [roadmap](https://github.com/BentoBoxWorld/BentoBox-rs/blob/main/ROADMAP.md).
