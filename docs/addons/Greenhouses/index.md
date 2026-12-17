# Greenhouses

Greenhouses is a BentoBox add-on to power-up your island world! It enables players to build their own biome greenhouses complete with weather, friendly mob spawning, unique plant growth, and even block erosion!

Greenhouses are made out of glass and must contain the blocks found in the Biome Recipe to be valid. There is a recipe GUI. Once built, the greenhouse can be used to grow plants with bonemeal, and it may spawn biome-specific mobs. If you include a hopper with water in it, snow will form inside the greenhouse when it rains. If you put bonemeal in the hopper, biome-specific plants will grow. Some blocks can also transform over time due to "erosion".

Created and maintained by [tastybento](https://github.com/tastybento).

{{ addon_description("Greenhouses") }}

## Features

* Craft your own self-contained biome greenhouse on an island (or elsewhere if you like)
* Greenhouses can grow plants that cannot normally be grown, like sunflowers
* Friendly mobs can spawn if your greenhouse is well designed - need slimes? Build a swamp greenhouse!
* Blocks change in biomes over time - dirt becomes sand in a desert, dirt becomes clay in a river, for example.
* Greenhouses can run in multiple worlds.
* Easy to use GUI shows greenhouse recipes (e.g. **/is greenhouses**)
* Admins can fully customize biomes and recipes

## How to Build A Greenhouse

This example is for when you are in the BSkyBlock world. For AcidIsland, just use /ai instead of /island.

1. Make glass blocks and build a rectangular set of walls with a flat roof.
2. Put a hopper in the wall or roof.
3. Put a door in the wall so you can get in and out.
4. Type **/island greenhouses** and read the rules for the greenhouse you want.
5. Exit the GUI and place blocks, water, lava, and ice so that you make your desired biome.
6. Type **/island greenhouses** again and click on the biome to make it.
7. Type **/island greenhouses help** to see other options.

### Once made:

* Use bonemeal to grow small plants on grass blocks immediately in the greenhouse.
* Or place bonemeal in the hopper to have the greenhouse sprinkle bonemeal automatically. Come back later to see what grows!
* Place a bucket of water (or more) in the hopper to cause snow to fall in cold biomes. Snow will fall when it rains in the world. Each snowfall empties one bucket of water.
* In greenhouses whose recipe needs ice, snowfall can also freeze still surface water into ice, like a pond outside. Only water above the recipe's water requirement freezes, so freezing never breaks the greenhouse. The ice stays after the rain stops.
* Friendly biome-specific mobs may spawn in your greenhouse - the usual rules apply (be more than 24 blocks away).

## FAQ

* Can I use stained glass? Yes, you can. It's pretty.
* Can I fill my greenhouse full of water? Yes. That's an ocean.
* Will a squid spawn there? Maybe... okay, yes it will if it's a big enough ocean.
* How do I place a door high up in the wall if the wall is all glass? Place it on a hopper.
* How do I place a door on a hopper? Crouch and then place it.
* Can I use metal doors? Yes.
* Can I use a trap door? Yes.
* Can I grow swamp flowers with this? Yes. Make a swamp biome and use bonemeal.
* How much bonemeal is used to grow plants? One per successful plant.
* How much water do I need to put into the hopper to make it snow? One bucket of water (just the water) is used up every time it rains. This only happens in cold biomes.
* Why is the water in my cold greenhouse turning to ice? When it snows in a greenhouse whose recipe needs ice (`icecoverage` above 0), surplus still water at the surface can freeze. It uses the same `snowdensity` chance as snow and never freezes the water below the recipe's `watercoverage`. If you don't want ice, keep the water close to the recipe's minimum.
* Can I build a Nether greenhouse? Try it and see... (Actually, you may need permission)
* Can I build greenhouses in the Nether? Yes. You can colonize the nether with them.
* What kind of mobs spawn in the biomes? It's what you would expect, wolves in Cold Taiga, horses on plains, etc.
* How can an admin update the Nether greenhouse to have a chance to spawn Wither Skeletons? Add the mob to the `NETHER` recipe in `biomes.yml` — see [Customising mob spawns](#customising-mob-spawns-example-wither-skeletons) below.

## Required Plugin

This version of Greenhouses is an add-on for BentoBox and will not run stand-alone!

1. BentoBox - make sure you use the latest version! Greenhouses needs BentoBox 3.24.0 or later, Paper 1.21.11 to 26.4 and Java 25.

## Installation and Configuration

1. Download and install BentoBox if you haven't done so already
2. Download the add-on
3. Place into the BentoBox addon's folder
4. Restart your server
5. The addon will make a data folder called greenhouses. Open that folder.
6. Check **config.yml** and edit to be what you want, note the list of world names.
7. Configure the **biomes.yml** if you wish (advanced).
8. Type **/bsbadmin greenhouses reload** in the game to reload the config or restart the server.
9. Done!

A notable `config.yml` option:

??? note "sample-ticks"
    How often, in server ticks (20 = 1 second), random spots in each greenhouse are picked for mob spawning and block conversion. Lower values spread the work more evenly. This does not change the overall rates, which are set by `mobtick` and `blocktick`: on average each spot still gets one chance per `mobtick` or `blocktick`, so mobs arrive gradually instead of all at once.

    Default: `20`

To make your first greenhouse, build a glass box and type **/is greenhouses make** to see what kind of greenhouse you get. Type **/is greenhouses** to see the recipes.

## Upgrading

Read the file release notes for changes and instructions on how to upgrade.

## Player Commands

Add these commands to /island, /ai. The command label is `greenhouse`, with the aliases `gh` and `greenhouses`.

* **greenhouses** - opens the recipe GUI; clicking on a recipe tries to make that greenhouse
* **greenhouses help** - lists these commands
* **greenhouses make [recipe]**: Tries to make a greenhouse, by finding the first valid recipe or by using the named one
* **greenhouses remove**: Removes a greenhouse that you are standing in if you are the owner

## Admin Commands

Registered under your game mode's admin command, e.g. `/bsbadmin greenhouses` or `/acid greenhouses`. The label is `greenhouses`, with the aliases `greenhouse` and `gh`.

| Command | What it does |
|---|---|
| `list [player] [page]` | Paginated list of greenhouses, optionally just one player's. Records that failed to load are **always** listed too, with the reason. |
| `info [id]` | Recipe, owner, world, location, bounding box, area, original biome, hopper, broken status and missing blocks. With no ID, uses the greenhouse you are standing in. |
| `delete <id>` | Deletes a record — loaded or not — after asking you to confirm. |
| `tp <id>` | Teleports you to the middle of the greenhouse floor. Alias: `teleport`. |
| `verify [id]` | Re-checks one or all greenhouses against their recipe and reports what is missing. Alias: `check`. |
| `reload` | Re-reads `biomes.yml`, then re-loads the greenhouses from the database. |
| `edit [recipe]` | Opens the [recipe editor](#in-game-recipe-editor), or one recipe's editor. |
| `build <recipe> [x y z] [WxDxH] [keep\|clear]` | Builds a [test greenhouse](#test-greenhouse-builder) for a recipe, around you or at the given floor centre. |

- IDs come from `list` and can be shortened to any prefix that matches **only one** greenhouse. An ambiguous prefix is treated as no match rather than a guess, because deleting the wrong greenhouse cannot be undone.
- Everything except `tp`, `edit` and `build` works from the server console.
- Greenhouse records that cannot be loaded — overlapping, unknown recipe, missing world, no location — are kept in memory with the reason instead of being silently dropped. That is what makes them listable and deletable.
- Records are never deleted automatically. Removing a player's greenhouse without being asked would be worse than a recurring warning.

!!! tip "Overlapping greenhouses"
    If two persisted greenhouses overlap, one is skipped at startup and named in the log along with the record it overlaps. Use `/bsbadmin greenhouses list` to see the skipped records and why, then `/bsbadmin greenhouses delete <id>` to remove the one you do not want. No database editing and no restart needed.

### Admin hub

Running `/bsbadmin greenhouses` with no arguments opens a GUI that gives access to every admin tool. From the console, the command still shows help. The hub has these buttons:

- **Recipes** opens the recipe editor.
- **Greenhouses** opens the greenhouse browser.
- **Build a test greenhouse** builds a test greenhouse where you stand.
- **Check all greenhouses** re-checks every greenhouse.
- **Reload** reloads, after you confirm.

Each button appears only if you have the permission for that sub-command, and it runs the same command you would type, so the permission checks and messages are the same.

The browser lists every greenhouse, including any that failed to load, and can be filtered by owner. In the browser:

| Click | What it does |
|---|---|
| Left-click | Teleports to the greenhouse |
| Right-click | Checks it |
| Shift-click | Shows its details |
| ++q++ | Deletes it, after a confirmation dialog |

### In-game recipe editor

`/bsbadmin greenhouses edit [recipe]` (permission `[gamemode].greenhouses.admin.edit`) creates, edits, duplicates and deletes biome recipes without touching `biomes.yml` or restarting. You can change every part of a recipe:

- icon, name and description;
- biome, priority and permission;
- water, lava and ice coverage;
- [per-habitat mob limits](#mob-limits-per-habitat);
- required blocks, plants, mobs (including variants) and block conversions.

Blocks can be picked from a searchable list or by clicking an item in your inventory.

When you save:

- The recipe is checked first.
- `biomes.yml` is backed up to `backups/`, and the last 10 backups are kept.
- Only the recipe you changed is rewritten, and comments are kept.
- Greenhouses use the new rules straight away, with no restart.

Each admin's unsaved changes are kept until they save or discard them. If another admin saves the same recipe while you are editing, you can overwrite their version or start again from it. Deleting a recipe never deletes greenhouses: the greenhouses that used it are listed as unloaded instead.

### Test greenhouse builder

`/bsbadmin greenhouses build <recipe> [x y z] [WxDxH] [keep|clear]` (permission `[gamemode].greenhouses.admin.build`) builds a working greenhouse for a recipe and registers it:

- glass walls;
- a door in a style that suits the biome, on the side you face;
- a roof hopper filled with bone meal;
- the blocks, water and lava the recipe needs (ocean greenhouses are flooded, and Nether ones get lava).

`keep` builds around whatever is already there, such as a tree. `clear` empties the space first, after you confirm. `~ ~ ~` coordinates work.

## Customising mob spawns (example: Wither Skeletons)

Every mob a greenhouse can spawn is defined per recipe in `plugins/BentoBox/addons/Greenhouses/biomes.yml`, so adding a new mob is just a config edit. Each entry in a recipe's `mobs:` section has the format:

```
ENTITY_TYPE: chance:BLOCK_TO_SPAWN_ON
```

For example, to give the Nether greenhouse a chance to spawn Wither Skeletons, find the `NETHER:` recipe and add one line to its `mobs:` section:

```yaml
NETHER:
  # ...
  mobs:
    ZOMBIFIED_PIGLIN: 10:NETHERRACK
    PIGLIN: 10:NETHERRACK
    STRIDER: 10:LAVA
    ENDERMAN: 5:NETHERRACK
    WITHER_SKELETON: 5:NETHERRACK
```

This gives a 5% chance per spawn attempt for a Wither Skeleton to appear on a netherrack block inside the greenhouse. The spawn-on block can be any block in the greenhouse — for a more fortress-like feel you could use `WITHER_SKELETON: 10:NETHER_BRICKS` instead, but then players need nether bricks inside the greenhouse for it to trigger.

Apply the change with **/bsbadmin greenhouses reload** (or your game mode's admin equivalent, e.g. **/acid greenhouses reload**), or restart the server. Existing greenhouses pick up the new mob without being rebuilt.

Things to keep in mind:

* **All the chances in one recipe must add up to 100 or less.** If a new entry pushes the total over 100, that mob is skipped and an error is logged on load (`Mob chances add up to > 100% in NETHER biome recipe! Skipping ...`).
* Spawning is also limited by the recipe's `moblimit` and `maxmobs` values, and by the mob tick interval in `config.yml` — so a low percentage can feel rare in practice.
* The `ENTITY_TYPE` must be a valid [Bukkit EntityType](https://jd.papermc.io/paper/1.21.5/org/bukkit/entity/EntityType.html) name; unknown names are skipped with a warning.
* On Minecraft 26.x the mooshroom is `MOOSHROOM`, not `MUSHROOM_COW`. Rename any `MUSHROOM_COW` entries in your `biomes.yml`.
* The same changes can be made in game with the [recipe editor](#in-game-recipe-editor).

### Mob limits per habitat

`moblimit` is the number of floor blocks each mob needs, which is the wrong measure for a deep ocean, a lava lake or flying mobs. A recipe can set three more optional keys in `biomes.yml`. Each counts its own mobs, and each value is the number of blocks per mob:

| Key | Mobs it counts | Space it is measured against |
|---|---|---|
| `moblimit-water` | Mobs that spawn on water | Water blocks |
| `moblimit-lava` | Mobs that spawn on lava | Lava blocks |
| `moblimit-air` | Flying mobs: allays, bats, bees, ghasts, parrots, phantoms and vexes | The greenhouse's internal volume |

Ground mobs use `moblimit`, and `maxmobs` caps the total. If a limit is not given, those mobs share `moblimit` with the ground mobs. The shipped `biomes.yml` sets:

- `moblimit-water`: beaches, snowy beach and ocean (9), and river (1);
- `moblimit-lava`: nether and warped forest (9);
- `moblimit-air`: jungle and dripstone caves (27), and soul sand valley (64).

`moblimit` is exact: 81 blocks at 9 blocks per mob gives 9 mobs, not 10. Natural (vanilla) spawns inside a greenhouse are cancelled, so only the recipe's own mobs appear.

## Permissions

A full list of permissions is [here](Permissions).

Permission to use specific biomes can be added in biomes.yml.

For example, the permission for the Nether biome is **greenhouses.biome.nether** and is set here:

 NETHER:

    permission: greenhouses.biome.nether

The permission can be anything you like, e.g., a rank permission, **myserver.VIP**.

### General permissions are:

  greenhouses.player:

     description: Gives access to player commands
     default: true

  greenhouses.admin:

     description: Gives access to admin commands
     default: op

Each admin sub-command also has its own node — `greenhouses.admin.list`, `.info`, `.delete`, `.tp`, `.verify`, `.reload`, `.edit` and `.build` — all defaulting to `op`. Operators need no action, but if you grant admin access through a permissions plugin, grant these nodes too.

## Translations

{{ translations("Greenhouses") }}

!!! note "What's new in v1.12.0 — water freezes when it snows"
    **Released:** 2026-12-17

    Compatibility: BentoBox API 3.24.0 or later · Paper 1.21.11 to 26.4 · Java 25. No config changes.

    - 🧊 **Water freezes when it snows.** In greenhouses whose recipe has `icecoverage` above 0, snow landing on a still water source at the surface can turn it to ice, using the same `snowdensity` roll as snow. Only the surplus freezes: water never drops below the recipe's `watercoverage`, and only still water counts towards the surplus, so freezing can't break a greenhouse. The ice stays after the rain stops. Contributed by [preston16161](https://github.com/preston16161) — their first contribution.
    - 🔡 **French translation reviewed** and reworded throughout.
    - 🐛 Fixed possible null-pointer errors when removing a greenhouse with no world, and when setting a roof hopper on a greenhouse with no world.
    - Published for Minecraft 26.2, 26.3 and 26.4 on Modrinth, CurseForge and Hangar.

    🔡 **French locale.** BentoBox adds new locale keys to existing files but does not update changed ones. To get the reviewed French text, delete `plugins/BentoBox/locales/Greenhouses/fr.yml` and restart.

    [Release v1.12.0](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.12.0)

??? warning "What's new in v1.11.0 — admin hub and recipe editor; requires BentoBox 3.24.0"
    **Released:** 2026-11-22

    Compatibility: BentoBox API 3.24.0 or later · Paper 1.21.11 to 26.3 · Java 25.

    - 🔡 **Admin hub.** `/[admin_command] greenhouses` now opens a GUI that gives access to every admin tool: edit recipes, browse greenhouses, build test greenhouses, check them all and reload. See [Admin hub](#admin-hub).
    - 🔡 **In-game recipe editor.** `/[admin_command] greenhouses edit [recipe]` creates, edits, duplicates and deletes biome recipes without touching `biomes.yml` or restarting. See [In-game recipe editor](#in-game-recipe-editor).
    - 🔡 **Test greenhouse builder.** `/[admin_command] greenhouses build <recipe>` builds a working greenhouse for any recipe where you stand. See [Test greenhouse builder](#test-greenhouse-builder).
    - ⚙️ **Smoother mob spawning and block conversion.** Both used to scan every block of every greenhouse in a single tick, so a greenhouse filled to its mob cap all at once. They now run every `sample-ticks` ticks (new setting, default `20`) on a random sample of spots. Average rates are unchanged, and mobs are counted inside each greenhouse's own area rather than across the whole world.
    - **Separate mob limits for water, lava and air.** New optional recipe keys `moblimit-water`, `moblimit-lava` and `moblimit-air`. See [Mob limits per habitat](#mob-limits-per-habitat).
    - 🐛 **Natural spawns inside greenhouses are blocked.** The spawn guard only matched wall and roof blocks, so taiga greenhouses filled with wolves and Nether ones with ghasts, magma cubes and zombified piglins.
    - 🐛 `moblimit` allowed one mob too many; plants are now placed only where they can survive; chances totalling exactly 100% are no longer rejected.
    - 🔡 **Recipe descriptions and MiniMessage colours** in the recipe panel, translated into all 22 languages.
    - New permissions `[gamemode].greenhouses.admin.edit` and `[gamemode].greenhouses.admin.build`, both defaulting to `op`.

    🔺 **Requires BentoBox 3.24.0 and Paper 1.21.11+.** The recipe editor and admin hub use BentoBox's new dialog and paged-panel API, so older BentoBox versions refuse to load this addon. Update BentoBox first.

    🔺 **`biomes.yml` is not replaced.** The shipped file has changed: recipes have descriptions and MiniMessage names, the per-habitat mob limits are set, and `MUSHROOM_COW` is now `MOOSHROOM`. Your file is kept as it is. To use the new defaults, merge the changes in yourself or rename your file so a fresh one is generated. In both cases, rename any `MUSHROOM_COW` entries to `MOOSHROOM`, because the old name is not valid on 26.x.

    🔡 **Locale files.** To get all the text fixes, delete `plugins/BentoBox/locales/Greenhouses/` before you start the server. BentoBox adds new locale keys to existing files, but it does not update keys that changed.

    [Release v1.11.0](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.11.0)

??? warning "What's new in v1.10.2 — fixes a crash on Paper 26.2"
    **Released:** 2026-09-06

    Compatibility: BentoBox API 2.7.1 · Minecraft 1.21.5+ · Java 21. No config or locale changes.

    - 🐛 **Plant growth no longer crashes when a hopper runs out of bone meal.** When the roof hopper held a single bone meal and at least one plant grew, Greenhouses wrote the remainder back as a zero-amount item. Older servers tolerated that silently; Paper 26.2 throws `IllegalArgumentException: amount must be greater than 0` from `EcoSystemManager.setBoneMeal` on every plant tick and aborts the growth pass for that greenhouse. The last bone meal is now simply removed from the hopper.

    🔺 **If you are on Paper 26.2 or newer, this update is strongly recommended.** Every greenhouse whose hopper empties will otherwise log this error each tick and stop growing plants until bone meal is added again.

    [Release v1.10.2](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.10.2)

??? warning "What's new in v1.10.1 — recount if you run Limits"
    **Released:** 2026-09-01

    Compatibility: BentoBox API 2.7.1 · Minecraft 1.21.5+ · Java 21. No config or locale changes.

    - 🐛 **Greenhouses no longer lets mobs slip past the Limits addon.** When Limits cancelled a spawn at an entity limit, Greenhouses carried on with the never-spawned entity, ran its "does this mob fit inside the glass?" check and, when it did not fit (ghasts are 4×4×4, so often), called `remove()` on it. Paper fires an `EntityRemoveEvent` for that even though the mob never entered the world, and Limits counted it as a real removal, so its counter crept downward and the next spawn was let through — the reported case was ghasts at 4/3. Cancelled spawns are now left alone entirely. Limits 1.30.1 contains the matching hardening on its side.

    🔺 **If you saw this,** Limits' counter for the affected island is still wrong until it is rebuilt. Have the player run `/[player_command] limits recount` (or run the admin `/[admin_command] limits calc <player>`) once after updating.

    [Release v1.10.1](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.10.1)

??? note "What's new in v1.10.0 — admin commands"
    **Released:** 2026-07-26

    Greenhouses finally has an admin command tree. Compatibility: BentoBox API 2.7.1 · Minecraft 1.21.5+ · Java 21.

    - 🛠️ **Admin commands.** `list`, `info`, `delete`, `tp`, `verify` and `reload`, registered under your game mode's admin command (e.g. `/bsbadmin greenhouses`). See the Admin Commands section above. Greenhouse records that cannot be loaded — overlapping, unknown recipe, missing world, no location — are now kept in memory with the reason instead of being silently dropped, which is what makes them showable and deletable. Records are still never deleted automatically.
    - ⚙️ **New permissions.** The six sub-commands each have their own node under `greenhouses.admin.*`, all defaulting to `op`. They were missing from `addon.yml` entirely before this release, which is why nothing but op access worked.
    - 🐛 **Checking a greenhouse whose recipe no longer exists no longer throws an NPE.** When a database record names a recipe that is not in `biomes.yml`, the check now reports `FAIL_UNKNOWN_RECIPE`.
    - 🐛 **`getFloorHeight` no longer throws on a record with no location** — the very records most likely to be broken. It falls back to the bounding box.
    - 🔺 **Snow now reports success from every column it scanned,** not just the last one. `SnowTracker` was overwriting its result on each column, so a greenhouse that made snow in ninety columns and missed the last reported failure — and that value decides whether water is consumed from the hopper.
    - 🧹 All 68 open SonarCloud issues resolved, five methods refactored below the cognitive-complexity threshold, dead code removed, and the test suite grown from 177 to 224 tests.

    🔡 **Translators wanted.** The admin commands add messages under `greenhouses.commands.admin.*`, currently English only. The other 24 locale files fall back to the key names until they are translated.

    🔺 **Three player commands were deleted — but none of them worked.** `InfoCommand`, `ListCommand` and `RecipeCommand` were unregistered stubs with placeholder bodies. `InfoCommand` even declared itself under the label `make`, which would have collided with the real make command had anyone ever enabled it. This page previously listed `greenhouses list` and `greenhouses recipe` as working player commands; they were not, and that has been corrected. `/is greenhouses` with no arguments still opens the recipe GUI.

    [Release v1.10.0](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.10.0)

??? warning "What's new in v1.9.6 — overlapping greenhouses are now diagnosable"
    **Released:** 2026-07-25

    - 🐛 **Overlapping greenhouses are now diagnosable.** If two persisted greenhouses overlap, one is skipped at startup — but the log line used to say only `Greenhouse overlaps with another greenhouse. Skipping...`, which gave you nothing to act on and repeated on every restart. The warning now names **both** records with their `uniqueId`, recipe, owner, world, location and bounding box, and tells you how to fix it. The summary line reads `Loaded 63 greenhouses out of 65 in the database.` and closes with a tally of how many were skipped.
    - 🔺 **Greenhouse load order is now deterministic.** Greenhouses were loaded in whatever order the database returned, so with two overlapping records either could win, and it could flip between restarts. They are now sorted by `uniqueId` before loading, so the outcome is stable until you remove one of the records.
    - ⚙️ **Duplicate `SQUID` entry removed from the `OCEAN` recipe** in `biomes.yml`. It was listed twice, which triggers a duplicate-key warning from SnakeYAML on newer server versions. YAML keeps the last occurrence, so the effective value (`20:WATER`) is preserved and mob spawning is unchanged.

    ⚙️ **The `biomes.yml` fix does not apply itself.** Your server already has its own `biomes.yml` on disk and the addon will not overwrite it. If you see a SnakeYAML duplicate-key warning for `SQUID`, open `plugins/BentoBox/addons/Greenhouses/biomes.yml`, find the `OCEAN` section, and delete the first of the two `SQUID:` lines. First-time installs get the corrected file automatically.

    🔺 **This release reports overlapping greenhouses but does not remove them.** Skipped records are left in the database on purpose — silently deleting a player's greenhouse would be worse than a recurring warning. In 1.9.6 you had to remove the stale record yourself using the `uniqueId`s now printed in the log; 1.10.0 adds admin commands that do it in-game.

    [Release v1.9.6](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.9.6)

??? note "What's new in v1.9.5"
    **Released:** 2026-06-03

    A bug-fix release focused on plant growth and the recipe GUI. See the full [Release v1.9.5](https://github.com/BentoBoxWorld/Greenhouses/releases/tag/1.9.5) notes.

    - 🔡 Fixed a GUI colour bleed where the Nether recipe entry's red colour code was never reset, turning the rest of the recipe panel text red. Tall/double plants (sunflowers, lilacs, rose bushes, etc.) now correctly place their upper half.
    - Glow Lichen now grows on land blocks (e.g. `GLOW_LICHEN: 10:STONE`) instead of being treated as underwater-only.
    - The `maxmobs` limit is now enforced on every spawn, so greenhouses can no longer overshoot the configured mob maximum.
