# Challenges

**Challenges** lets your players **complete various customizable challenges and receive rewards**!

Created and maintained by [BONNe](https://github.com/BONNe).

{{ addon_description("Challenges") }}

## Installation

1. Place the addon jar in the addons folder of the BentoBox plugin
2. Restart the server
3. Follow [Getting started](#getting-started) below to load some challenges. The addon ships with none active.

## Getting started

A fresh install has **no challenges and no levels**. Until an admin adds some, players who run `/[player_command] challenges` are only told that challenges are not set up in that world yet. Challenges are stored per game mode, so repeat these steps for each game mode you run.

1. Join the server as an admin and run `/[admin_command] challenges` (for example `/bsbadmin challenges` for BSkyBlock or `/acid challenges` for AcidIsland). This opens the Admin GUI for that game mode.
2. Load a set of challenges. Most servers should use the [Web Library](#web-library), which has ready-made challenge packs for the different game modes.
3. Check the result as a player with `/[player_command] challenges` (for example `/island challenges`).
4. Adjust anything you like with **Edit Challenge** and **Edit Level** in the Admin GUI.

There are four ways to get challenges into a game mode:

| Method | Admin GUI button | Use it when |
| --- | --- | --- |
| [Web Library](#web-library) | **Library** | You want a ready-made, up-to-date pack. **Recommended.** |
| Bundled defaults | **Import Database**, then choose `default` | The server cannot reach GitHub. `default.json` is saved to `addons/Challenges/` on first start. |
| [Template file](#template) | **Import Template** | You prefer to write challenges in YAML and import them in bulk. |
| By hand | **Add Challenge** / **Add Level** | You want to build your own from scratch. |

!!! warning
    **Library**, **Import Database** and **Import Template** all replace the challenges and levels that the game mode already has. Player progress is kept. Use **Export Challenges** first if you want a backup.

## Web Library

The Web Library is a public collection of challenge packs that the addon downloads from the [BentoBoxWorld/weblink](https://github.com/BentoBoxWorld/weblink/tree/master/challenges) repository. It is the easiest way to get a full set of challenges, and it is where new and updated packs are published.

### Installing a pack

1. Run `/[admin_command] challenges` to open the Admin GUI.
2. Click the **Library** button (cobweb icon, bottom right). If it shows a barrier with "Library download requested...", the list is still downloading: wait a few seconds and it changes by itself.
3. Pick a pack. Hover over an entry to see its author, description, the game mode it was written for, and its language.
4. Confirm when asked. Depending on the server, this is a dialog, or you type `confirm` in chat. The pack is downloaded and imported into the game mode you opened the Admin GUI for.

The list is filtered by language. It starts on your Minecraft client language, or English if there are no packs in your language. Click the **Language** button at the top of the Library to see packs in other languages. The cobweb button next to it, **Download Libraries**, fetches the list again if you want to check for new packs without waiting.

!!! warning "Installing a pack replaces your current challenges"
    Since v1.9.0, installing a pack removes all challenges and levels the game mode already has, then loads the pack. This is the same as **Import Database** and **Import Template**. Player progress is kept. The old challenges are only removed once the download has been read successfully, so a failed download leaves them as they were. If you have built your own challenges, click **Export Challenges** first to keep a copy.

    Older versions refused to install into a game mode that already had challenges ("Challenges already exist in your world. Cannot proceed!"). There, click **Challenge Wipe** (TNT icon) first. Challenge Wipe removes challenges and levels only. Right-clicking that button switches it to **Complete Wipe**, which also removes all player progress.

### Available packs

| Pack | Written for | Languages |
| --- | --- | --- |
| Skyblock | BSkyBlock | en, de, es, fr, ru, zh-CN |
| AcidIsland | AcidIsland | en, de, es, fr, ru, zh-CN |
| Poseidon | Poseidon | en, de, es, fr, ru, zh-CN |
| Gusher Challenges | Gusher | en |
| default | BSkyBlock | en, ru, zh-CN |
| ASkyBlock | BSkyBlock | en, de, zh-CN |

**Skyblock** is the current pack for skyblock-style game modes and targets vanilla 1.21+. **default** is the same set that ships inside the addon jar, and **ASkyBlock** is the challenge set from the old ASkyBlock plugin. The list changes over time, so the Library in game is always the authoritative version.

"Written for" is a recommendation, not a restriction. Any pack can be installed into any game mode, and its challenges are stored under that game mode.

### If the Library is unavailable

- The Library button shows a structure void icon and does nothing when BentoBox is not allowed to contact GitHub. Set `web.github.download-data: true` in BentoBox's `config.yml` and restart.
- If the server has no outbound access to GitHub, use **Import Database** and choose `default` to load the bundled challenges instead. You can also download a pack's `.json` file from the [weblink repository](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library), put it in `addons/Challenges/`, and load it with **Import Database**. When that folder holds only one `.json` file, Import Database skips the list and asks for confirmation straight away.

### Sharing your own pack

Click **Export Challenges** in the Admin GUI to save a game mode's challenges and levels to a `.json` file in `addons/Challenges/`. That file can be loaded on another server with **Import Database**, or submitted to the [weblink repository](https://github.com/BentoBoxWorld/weblink) as a pull request to have it added to the Library.

## Configuration

### config.yml

Config file contains main functions for the addon.

The latest config.yml can be found [here](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/config.yml).

??? note "gui-settings.undeployed-view-mode"
    How undeployed challenges appear in the player GUI.

    - `VISIBLE` — undeployed challenges are always shown.
    - `HIDDEN` — undeployed challenges are never shown.
    - `TOGGLEABLE` — the player GUI gets a button so each player can show or hide undeployed challenges themselves. Defaults to shown, so it starts out like `VISIBLE`. Handy for hyping upcoming challenges while letting players tidy their view.

    Default: `VISIBLE`

??? note "gui-settings.open-anywhere"
    Allow players to open the challenges GUI without being on their island. Completing a challenge still requires being on the island when world protection is enabled.

    Default: `false`

??? note "gui-settings.description-color"
    Default colour applied to every line of a challenge's own description text, so you do not have to prefix each challenge with the same colour. Uses MiniMessage tags, including hex (e.g. `<white>`, `<#55FFFF>` or `<color:#55FFFF>`); legacy `&` codes also still work. Leave empty for no default. A colour written in the description itself still overrides this. Does not affect per-challenge locale overrides.

    Default: `''`

??? note "gui-settings.reward-text-color"
    Default colour applied to every line of a challenge's own reward text, both first-time and repeat reward text. Same format as `description-color`. Leave empty for no default.

    Default: `''`

??? note "include-undeployed"
    Whether undeployed challenges count towards level completion. Disabling this means only deployed challenges count, so an undeployed challenge will not block a level from being completed.

    Default: `true`

### Template

Challenges addon contains a template file which can be used to import challenges into database. This file is useful for bulk challenge adding for people that do not like to use ingame-gui. However, be aware, that not all functions are available for the template file, and some items/options can be added only via GUI.
You can have as many template files as you want. Admin GUI will allow choosing which one you want to import.
The example template file: [template.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/template.yml)

!!! tip
    The template file must contain both: challenges and levels. Without them, it will not work.

??? question "What is challenge type?"
    Challenges addon has 4 different types of challenges. Each type offers different things to be tested for challenge to be marked as completed. These types are:
    
    - Inventory Challenge (`INVENTORY_TYPE`) - challenge that requires items in player inventory to be completed.
    - Island Challenge (`ISLAND_TYPE`) - challenge that requires blocks or entities on the player island to be completed.
    - Other Challenge (`OTHER_TYPE`) - challenge that requires player XP, money or island level to be completed.
    - Statistic Challenge (`STATISTIC_TYPE`) - challenge that requires certain value from player statistic to be completed.

??? question "What are team challenges?"
    Any challenge can additionally be marked as a **team challenge** — a challenge that is only available to islands with a team. Team challenges can require a configurable percentage of the team to be online before they can be completed, and support two collaborative modes:

    - **Aggregate ("Pooled Tribute")** — the required items or statistics are summed across the online members. When items are consumed, the cost is split equitably across contributors: everyone chips in equally, and anyone short gives what they have while the rest cover the difference.
    - **Per-member ("Roll Call Feast")** — every present member must contribute their own share, so no one can freeload; the configured amount is the team total, split across the online members.

    Rewards go to every online member, completion and cooldown are shared by the whole team, and team statistic challenges only count progress earned *while on the team*. Team challenges can be shown greyed-out to soloists as a recruitment nudge or hidden entirely. Five reference challenges — **All Hands on Deck**, **Pooled Tribute**, **Synchronized Build**, **Combined Effort** and **Roll Call Feast** — ship in the bundled `default.json`, and the admin challenge editor exposes toggles for all of these options.

??? question "Can a reward be made rare, or gambled for?"
    Yes. Each challenge can be given a percentage chance to actually grant its reward on completion, set per challenge in the admin editor. This lets you build "lucky" challenges where the reward is not guaranteed — useful for repeatable challenges and loot-style gameplay.

??? question "Can completing a challenge raise the island level?"
    Yes. A challenge or a level can award island level points directly through the [Level addon](/en/latest/addons/Level/), so challenges can feed into island progression instead of only handing out items, money and XP. Set it up in the admin editor alongside the other reward types.

??? question "Can a challenge require the player to be in a particular biome?"
    Yes, for island challenges. Island challenges have a **Required Biomes** option: the player must be standing in one of the chosen biomes to complete the challenge. Biomes are picked from a paginated biome selector in the admin GUI — left-click to add, right-click to clear. Biomes are stored by key, so the data stays robust across Minecraft versions and unknown biomes simply never match.

??? question "Can I specify an enchantment on required/reward items?"
    Unfortunately Spigot does not have a general item parsing mechanics. So plugin authors need to create their own. Challenges addon uses BentoBox [Item Parser](/en/latest/BentoBox/ItemParser/). If function is not supported by it, then you cannot. However, you can always use in-game admin GUI to set any items you want. There is not any limitation.

??? question "How I can know what values I can put in statistic challenge type?"
    The statistic type you can find here: [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html).
    
    Some information can be found in fandom site: [minecraft.fandom](https://minecraft.fandom.com/wiki/Statistics)
    
    However, there is not a place where you could find out what things you can specify. I would recommend to use ingame admin GUI for creating statistic challenges, as it has more options to detect which fields can fill.

### Customizable GUI's

This addon uses BentoBox's customizable GUI templates. We tried to be as simple as possible for customization, however, some features requires explanation.
You can find more information how BentoBox custom GUI's works here: [Custom GUI's](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "How can I customize GUI's"
    The addon creates a new directory under `/plugins/bentobox/addons/challenges` with a name `panels`
    
    Currently you can customize 3 GUI's:

    - Main Challenges Panel: `main_panel` - panel that is opened when player can see list of challenges.
    - Multiple Completion Panel: `multiple_panel` - panel that is opened when player wants to specify number of times challenge must be completed.
    - Gamemode Selection Panel: `gamemode_panel` - panel that is opened when `commands.global-command` is enabled in settings and there are multiple gamemodes installed.

    Each GUI contains functions that is supported only by itself.

??? question "What does `PREVIOUS`|`NEXT` button type?"
    This button is available in main_panel and gamemode_panel.
    The PREVIOUS and NEXT button types allows creating automatic paging, when you have more challenges than spaces in GUI.
    These types have extra parameters under data:
    - `target` - indicates if button will switch `LEVEL` or `CHALLENGE` in main_panel and `GAMEMODE` in gamemode_panel.
    - `indexing` - indicates if button will show page number.

    Example: 
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: challenges.gui.buttons.previous.name
        description: challenges.gui.buttons.previous.description
        data:
          type: PREVIOUS
          target: CHALLENGE
          indexing: true
        action:
          left:
            tooltip: challenges.gui.tips.click-to-previous
    ```

??? question "What does `CHALLENGE` button type?"
    This button is available in main_panel.
    The CHALLENGE button creates a dynamic entry for a challenge. Button will be filled only if there exist a challenge. F.e. if you have only 3 challenge, but defined 7 spots for challenges in the GUI, then only 3 spots will be filled. Other spots will be left empty.

    By default challenges will be ordered by their order numbers, however, you can specify a specific level to be in a specific slot with `id` parameter under data.
    
    ```yaml
      data:
        type: CHALLENGE
        id: example_challenge
    ```

    Specifying title, description and icon will overwrite dynammic generation based on database data. By default these values will be generated from database entries.
    This button supports 3 different action types:

    - COMPLETE - just completes a challenge once.
    - COMPLETE_MAX - completes a challenge as much as possible.
    - MULTIPLE_PANEL - opens multiple completion panel which allows to select how many times must be completed.

    Example: 
    ```yaml
      data:
        type: CHALLENGE
      actions:
        left:
          type: COMPLETE
          tooltip: challenges.gui.tips.click-to-complete
        right:
          type: MULTIPLE_PANEL
          tooltip: challenges.gui.tips.right-click-multiple-open
        shift_left:
          type: COMPLETE_MAX
          tooltip: challenges.gui.tips.shift-left-click-to-complete-all
    ```


??? question "What does `LEVEL` button type?"
    This button is available in main_panel.
    The LEVEL button creates a dynamic entry for a challenge level. Button will be filled only if there exist a level. F.e. if you have only 3 levels, but defined 7 spots for level in the GUI, then only 3 spots will be filled. Other spots will be left empty.

    By default levels will be ordered in their progression, however, you can specify a specific level to be in a specific slot with `id` parameter under data.
    
    ```yaml
      data:
        type: LEVEL
        id: example_level
    ```

    Specifying title, description and icon will overwrite dynammic generation based on database data. By default these values will be generated from database entries.
    
    Example: 
    ```yaml
      data:
        type: LEVEL
      actions:
        left:
          tooltip: challenges.gui.tips.click-to-select
    ```
    
??? question "What does `UNASSIGNED_CHALLENGES` button type?"
    This button is available in main_panel.
    The UNASSIGNED_CHALLENGES button allows to select a button for free challenges.
    It does not have any extra functions or dynamic generations.

??? question "What does `GAMEMODE` button type?"
    This button is available in gamemode_panel
    It generates a button for each GameMode addon that has Challenges installed.

??? question "What does `INCREASE`|`REDUCE` button type"
    This button is available in multiple_panel.
    These types allow increasing/reducing the number of challenge completion.

    Specifying `value: <number>` under `data` allows to set different custom number of increment/reducement.

??? question "What does `ACCEPT` button type"
    This button is available in multiple_panel.
    This type allows accepting input number and complete challenge that much time.

    Specifying `type: ACCEPT` under action allows to complete challenge. 
    Specifying `type: INPUT` under action asks the player to type a number. Since v1.9.0 this is a dialog with a text box where the server supports it, and chat otherwise.

## Commands

!!! tip
    `[player_command]` and `[admin_command]` are commands that differ depending on the gamemode you are running.
    The Gamemodes' `config.yml` file contains options that allows you to modify these values.
    As an example, on BSkyBlock, the default `[player_command]` is `island`, and the default `[admin_command]` is `bsbadmin`.

=== "Player commands"
    - `/challenges`: Access Player Challenges GUI. Contains either Challenges in current world or list of worlds where are Challenges enabled. This must be enabled in configuration.
    - `/[player_command] challenges [challenge] [number]`: Access BSkyBlock Player Challenges GUI. If challenge name is provided, than this method will complete that challenge once. If number is provided, than it will complete challenge from 0-number times.

=== "Admin commands"
    - `/challengesadmin`: Access Admin Challenges GUI. Contains list of worlds where Challenges are enabled. This must be enabled in configuration.
    - `/[admin_command] challenges`: Access BSkyBlock Admin Challenges GUI
    - `/[admin_command] challenges reload [hard]`: Ability to reload Challengs addon configuration. This method clears also cache data. Parameter hard allows to reset database connection.

## Permissions

!!! tip
    `[gamemode]` is a prefix that differs depending on the gamemode you are running.
    The prefix is the lowercased name of the gamemode, i.e. if you are using BSkyBlock, the prefix is `bskyblock`.
    Similarly, if you are using AcidIsland, the prefix is `acidisland`.

=== "Player permissions"
    - `[gamemode].challenges` - (default: `true`) - Let the player use the '/[player_command] challenges' command.
    - `[gamemode].challenges.multiple` - (default: `true`) - Allows the player complete challenge multiple times at once.
    - `[gamemode].challenges.complete` - (default: `false`) - Let the player use the '/[player_command] challenges complete <challenge> <number>' command.
    - `addon.challenges` - (default: `true`) - Allows the access to '/challenges' command if it is enabled in the config.
    - `[gamemode].command.challengeexempt` - (default: `false`) - Allows blocking reward command executing for player.

=== "Admin permissions"
    - `[gamemode].admin.challenges` - (default: `op`) - Let the player use the '/[admin_command] challenges' command.
    - `[gamemode].admin.challenges.complete` - (default: `op`) - Let the player use the '/[admin_command] challenges complete' command.
    - `[gamemode].admin.challenges.reset` - (default: `op`) - Let the player use the '/[admin_command] challenges reset' command.
    - `addon.admin.challenges` - (default: `op`) - Allows the access to '/challengesadmin' command if it is enabled in the config. 

??? question "Something is missing?"
    You can find the comprehensive list of permissions in the [addon.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/addon.yml) file of this addon.  
    If something is indeed missing from the list below, please let us know!


## Placeholders

{{ placeholders_source(source="Challenges") }}

The `top_completed` placeholders rank by the number of different challenges completed in that game mode. With `store-island-data: true` they rank islands under the owner's name, otherwise they rank players. The ranking is rebuilt every 5 minutes. Empty places show a blank name and a count of `0`.

## FAQ

??? question "Can you add a feature X?"
    Please add it to the list [here](https://github.com/BentoBoxWorld/Challenges/issues).

??? question "Are there ready-made challenges or templates I can use?"
    Yes. Open the Admin GUI with `/[admin_command] challenges` and click **Library** to download a challenge pack for your game mode. See [Web Library](#web-library) for the steps and the list of packs.

??? question "How can I add a new challenge?"
    The official way is to add challenge via Admin GUI or Template file.
    Be aware, that template file is imported only after using proper icon in Admin GUI ("Import Template"). The GUI will allow choosing which template you will want to import into gamemode. 
    
    However, there is an option to edit exported database file. It can be done by exporting to file via: `/[admin_command] challenges` and clicking on "Export Database" button.

??? question "Can I enable challenges per island? So all island members has the same challenges?"
    Yes, you can do it via addon config file: `store-island-data: true`

??? question "Can I enable challenges per player?"
    Yes, you can do it via addon config file: `store-island-data: false`

??? question "Reward commands are not working. Why?"
    Most likely reward commands are not working because of incorrect definition. The command does not require `/` symbol before it.
    
    If you want to call command from player perspective, you need to add `[SELF]` before command call, f.e. `[SELF] kill` will result in player calling `/kill` command.

    It also could be caused by permissions. `[gamemode].command.challengeexempt` will prevent player to execute commands. Check if player does not have this permission.

??? question "How to add placeholders in reward commands?"
    Currently, addon do not support placeholders in reward commands. If that is necessary, you can request them in gitHub.
    
    Only placeholder that currently is supported in reward commands is `[player]` which returns player who completed challenge name.

??? question "I do not like order of elements in challenge description. Can I change it?"
    Yes, order of elements are defined in addon locales file.

    [Challenge Description](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L852-L994)
    [Level Description](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L995-L1042)

    Switching or removing parts of lore will change the order of elemetns displayed in it.

    ```yaml
        lore: |-
            [description]
            [status]
            [cooldown]
            [requirements]
            [rewards]
    ```

    Each of these parts are generated by tags below, and you can change them too. F.e. [status] part is generated from:

    ```yaml
    status:
        # Status message for completed unrepeatable challenge
        completed: "&2&l Completed"
        # Status message that contains number of completions for unlimited repeatable challenge
        completed-times: "&2 Completed &7&l [number] &r&2 time(-s)"
        # Status message that contains number of completions from max available for repeatable challenge
        completed-times-of: "&2 Completed &7&l [number] &r&2 out of &7&l [max] &r&2 times"
        # Status message that indicates that max completion count reached for repeatable challenge
        completed-times-reached: "&2&l Completed all &7 [max] &2 times"
    ```

## Changelog

!!! warning "What's new in v1.9.0 — requires BentoBox 3.25.0 and Java 25"
    **Released:** 2026-12-17

    Compatibility: BentoBox 3.25.0 · Minecraft 1.21.5 – 26.4 · Java 25.

    - 🏆 **Top completed placeholders.** `[gamemode]_challenges_top_completed_name_<1-10>` and `[gamemode]_challenges_top_completed_count_<1-10>` show a leaderboard of who has completed the most different challenges. See [Placeholders](#placeholders).
    - 💬 **Input uses BentoBox prompts.** Wherever Challenges asks a player or admin to type something (numbers, names, IDs, confirmations), it now shows a dialog with a text box where the server supports it, and asks in chat otherwise. To keep everything in chat, set `island.dialogs.prompts: false` in **BentoBox's** `config.yml`.
    - 📚 🔺 **Web Library installs replace existing challenges.** Installing a pack now removes the game mode's challenges and levels and loads the pack, as the confirmation always said. Before, it was refused if any challenges existed. Player progress is kept. See [Web Library](#web-library).
    - 🌐 French translation reviewed and updated.
    - 🔧 Published for Minecraft 26.2, 26.3 and 26.4. `plugin.yml` now depends on BentoBox, so if the jar is put in `/plugins` by mistake, BentoBox can move it to `plugins/BentoBox/addons`.

    🔺 **Update BentoBox to 3.25.0 and run Java 25 first.** This build won't load on older versions.

    🔡 **Locale note.** The cancel, done and confirm words and the "not a number" errors now come from BentoBox's locale (`prompts.*`). These keys in Challenges' `conversations` section are no longer used: `confirm-string`, `deny-string`, `exit-string`, `cancel-string`, `numeric-only`, `not-valid-value` and `prefix`. The unused `challenges.errors.exist-challenges-or-levels` key was removed. If you've customised `fr.yml`, compare it with the new bundled file.

    [Release v1.9.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.9.0)

??? note "What's new in v1.8.1"
    **Released:** 2026-09-05

    A bug-fix and translation release. Compatibility: BentoBox 3.14.0 · Minecraft 1.21.x · Java 21. No config keys were added or renamed.

    - 🐛 **Anvil-made enchanted books now count for inventory challenges.** Items that pass through an anvil (for example two enchanted books combined into a higher level) carry a `repair_cost` component, and the strict item comparison treated them as a different item, so such challenges could only be completed with "ignore metadata" — which then accepted *any* enchanted book. The repair cost is now disregarded when matching required items; enchantments, levels, names, lore and all other item data are still compared.
    - 🔡 **Traditional Chinese (`zh-TW`)** translation improved and brought to full coverage for the 1.8.0 strings. If you run a customised `zh-TW.yml`, delete it (or merge by hand) to pick up the improvements. Other languages are unaffected.

    [Release v1.8.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.1)

??? warning "What's new in v1.8.0 — toggleable undeployed challenges need a panel update"
    **Released:** 2026-07-26

    Compatibility: BentoBox 3.14.0 · Minecraft 1.21.x · Java 21.

    - ✨ **Optional reward chance.** Each challenge can now roll a configurable percentage chance to actually grant its reward, so rewards can be made rare or gambled for. Set per challenge in the admin editor.
    - 💎 **Island level rewards.** Completing a challenge or a level can raise the island level directly via the Level addon, so challenges feed into island progression instead of only handing out items, money and XP.
    - 🔡 **Biome requirement for island challenges.** Island challenges can require the player to be standing in one of a chosen set of biomes, picked from a new paginated biome selector in the admin GUI. Biomes are stored by key, so unknown biomes simply never match.
    - 🔡 ⚙️ 🔺 **Toggleable undeployed challenges.** `undeployed-view-mode: TOGGLEABLE` was previously a no-op that behaved like `VISIBLE`. It is now fully implemented: players get a button to show or hide undeployed challenges for themselves, defaulting to shown.
    - ⚙️ **Default text colour.** Two new settings — `gui-settings.description-color` and `gui-settings.reward-text-color` — apply a default MiniMessage colour to every line of a challenge's description and reward text, instead of prefixing every challenge by hand. A colour written in the text still overrides the default.
    - 📊 **Completion-percentage placeholders.** New `[gamemode]_challenges_completed_percent` and `[gamemode]_challenges_latest_level_completed_percent` placeholders for scoreboards, tab lists and other placeholder-driven displays.
    - 🔡 ⚙️ **Open the GUI off-island.** The new `gui-settings.open-anywhere` option lets players open the Challenges GUI without standing on their island. Completion itself still requires being on the island when world protection is enabled.
    - 🐛 Locked levels no longer show their "Congratulations…" unlock message while the status still reads locked.
    - 🐛 The player GUI now honours the per-challenge `removeWhenCompleted` flag, so completed one-time challenges flagged that way disappear as intended.
    - 🐛 Completing challenges for a player through admin mode now runs the level-completion check, so admin completions count toward finishing a level.
    - 🐛 With "ignore meta-data", potion requirements now compare the base potion type instead of treating potions as a blank item.
    - 🔡 Confirmation prompts now tell players to type `confirm` / `cancel`, so import/reset/wipe confirmations are no longer a guessing game.
    - ⚙️ The `include-undeployed` setting is now shipped and documented in `config.yml`.

    🔺 **Toggleable undeployed challenges need a panel update.** The new show/hide button lives in the player panel template (`panels/main_panel.yml`). Servers that already have that file will not see the button until they either delete it so it regenerates, or add the `TOGGLE_UNDEPLOYED` button to it by hand. Fresh installs get it automatically. `VISIBLE` and `HIDDEN` modes are unchanged.

    ⚙️ **New config keys** `gui-settings.open-anywhere`, `gui-settings.description-color`, `gui-settings.reward-text-color` and the top-level `include-undeployed` are added to your `config.yml` automatically with safe defaults — no behaviour change.

    🔡 **Locale note.** Several locale keys were added (reward chance, biome selector, toggle button, confirmation instruction and more). If you maintain custom translations, regenerate or merge them so the new strings appear.

    [Release v1.8.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.0)

??? note "What's new in v1.7.0"
    **Released:** 2026-07-01

    - 🔡 **Team challenges** — a brand-new class of challenge built for island teams. Team challenges only appear for players who have a team, can require a share of the team to be online, and can either pool resources or ask every member to chip in. Five ready-to-use examples ship in the bundled challenge set. See the *"What are team challenges?"* FAQ above for details.
    - **Clearer import errors.** Failures while importing challenges are now reported back to the admin running the import, with details, instead of being silently written to the console log.
    - 🔡 **All translations refreshed** — every locale file was synced with the English source, including the new team-challenge strings. If you maintain custom translations, re-check them against `en-US.yml`, as several new keys were added (team-challenge buttons, errors and lore).

    Existing challenges are unaffected — all team behaviour is opt-in and defaults to off. Requires BentoBox 3.14.0+.

    [Release v1.7.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.7.0)

??? warning "What's new in v1.6.0 — locale regeneration required"
    **Released:** 2026-04-13

    - 🔡 **All locale files migrated to MiniMessage.** Every locale file has been converted from legacy `&` color codes to MiniMessage tags. Delete `BentoBox/locales/Challenges/` and restart to regenerate updated files.
    - New challenge menu settings (contributed by @stuffyerface).
    - Improved Web Library panel: language filter added, descriptions word-wrapped, loading indicator shown while catalog downloads, malformed catalog entries handled gracefully.
    - Word-wrap applied to reward text in challenge and level lore for cleaner display.
    - **New downloadable challenge libraries** available via the in-game Web Library:
        - **Skyblock** — Modern Skyblock challenges with multiple progression paths (EN, ZH-CN, DE, ES, RU, FR)
        - **AcidIsland** — Nautical challenge progression from Shipwrecked to Admiral (EN, ZH-CN, DE, ES, RU, FR)
        - **Poseidon** — Default challenges for the Poseidon game mode (EN, ZH-CN, DE, ES, RU, FR)
    - Requires BentoBox API 3.12.0+.

    [Release v1.6.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.0)

??? note "What's new in v1.6.1"
    **Released:** 2026-05-26

    - 🐛 **Confirmation conversations no longer NPE on abandon.** The web library and the wipe/delete prompts in the admin GUI could flood the console with a `NullPointerException` when a confirmation conversation was abandoned instead of answered (for example, clicking a library entry several times before typing `confirm`, or letting the prompt time out). Abandons are now silently treated as no-ops.

    Drop-in replacement — no config or locale changes are required.

    [Release v1.6.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.1)

## Translations

!!! info "Translations for challenges"
    The translations do not cover the challenges.
    Each challenge has its own "display name" and "description" which are not localized to keep the configuration process as simple as possible for the end user.  
    You can however find or provide translations for various challenges on our [online Challenges Library](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library) on GitHub.

    There is also option to translate parts via locales [file](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L1248-L1270)

{{ translations("Challenges") }}

## API

Other plugins can access the Challenges addon data directly. However, addon requests are still a good solution for a plugins that do not want to use too many dependencies.

### Maven Dependency

Challenges provides an API for other plugins. This covers version 1.1.0 and onwards.

!!! note
    Add the Challenges dependency to your Maven POM.xml:

    ```xml
        <repositories>
            <repository>
                <id>codemc-repo</id>
                <url>https://repo.codemc.io/repository/bentoboxworld/</url>
            </repository>
        </repositories>
        
        <dependencies>
            <dependency>
                <groupId>world.bentobox</groupId>
                <artifactId>challenges</artifactId>
                <version>1.1.0</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```

Use the latest Challenges version.

The JavaDocs for Challenges can be found [here](https://ci.codemc.io/job/BentoBoxWorld/job/Challenges/ws/target/apidocs/index.html).

### Events

Plugins can listen to this addon's events directly.

=== "ChallengeCompletedEvent"
    !!! summary "Description"
        Event that is triggered when player completes a challenge.

        Event is only informative. Cannot be cancelled.

        Link to the class: [ChallengeCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeCompletedEvent.java)


    !!! question "Variables"
        - `String challengeId` - id of the challenge that was completed.
        - `UUID user` - id of the player who completed the challenge.
        - `Boolean admin` - indicates if challenge was completed by admin.
        - `Integer completionCount` - count of challenge completion.
        
    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String challenge = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            int count = event.getCompletionCount();
        }
        ``` 

=== "LevelCompletedEvent"
    !!! summary "Description"
        Event that is triggered when player completes a level.

        Event is only informative. Cannot be cancelled.

        Link to the class: [LevelCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/LevelCompletedEvent.java)


    !!! question "Variables"
        - `String levelId` - id of the level that was completed.
        - `UUID user` - id of the player who completed the level.
        - `Boolean admin` - indicates if level was completed by admin.
        
    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(LevelCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String levelId = event.getLevelID();
            boolean isAdmin = event.isAdmin();
        }
        ``` 

=== "ChallengeResetAllEvent"
    !!! summary "Description"
        Event that is triggered when all challenges are reset for player. It includes challenges level data.

        Event is only informative. Cannot be cancelled.

        Link to the class: [ChallengeResetAllEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetAllEvent.java)

    !!! question "Variables"
        - `String worldName` - name of the world where challenges were reset.
        - `UUID playerUUID` - id of the player who was targeted.
        - `Boolean admin` - indicates if reset was done by admin.
        - `String reason` - contains the reason for a reset.

    !!! warning "Constant Values"
        - `reason` - is set to "ISLAND_RESET" if done my player or "RESET_ALL" if done by admin.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetAllEvent event) {
            UUID user = event.getPlayerUUID();
            String worldName = event.getWorldName();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ``` 

=== "ChallengeResetEvent"
    !!! summary "Description"
        Event that is triggered when challenge is reset by admin.

        Event is only informative. Cannot be cancelled.

        Link to the class: [ChallengeResetEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetEvent.java)

    !!! question "Variables"
        - `String challengeID` - id of the challenge that was reset.
        - `UUID playerUUID` - id of the player who was targeted.
        - `Boolean admin` - indicates if challenge was reset by admin.
        - `String reason` - contains the reason for a reset.

    !!! warning "Constant Values"
        - `admin` -  is set to true. Non-admin reset for single challenge is not implemented yet.
        - `reason` - is set to "RESET".

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetEvent event) {
            UUID user = event.getPlayerUUID();
            String challengeId = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ```

### Addon Request Handlers

Addons are loaded as Pladdons, so plugins can use the addon's API directly and request handlers are optional. They remain available for plugins that prefer not to add a dependency.

More information about addon request handlers can be found [here](/en/latest/BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons/)

=== "challenge-list"
    !!! summary "Description"
        Returns a list of all challenges' uniqueIds that are defined in a given world.

    !!! question "Input"
        - `world-name`: String - the name of the world.

    !!! success "Output"
        The output is a `List<String>` containing the list of the uniqueIds of the challenges that are defined for the specified world.

    !!! failure
        This handler will return an empty list if the `world-name` has not been provided or if the `world-name` does not exist or is not a gamemode world.

    !!! example "Code example"
        ```java
        public List<String> getChallenges(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "challenge-data"
    !!! summary "Description"
        Returns a `Map<String, Object>` containing all the information about the requested challenge.

    !!! question "Input"
        - `challenge-name`: String - the unique ID of the requested challenge.

    !!! success "Output"
        The output is a `Map<String, Object>` with the following keys:

        - `uniqueId`: String - the unique ID of the requested challenge.
        - `name`: String - the display name for the challenge.
        - `icon`: ItemStack - the item that represents the challenge in GUIs.
        - `levelId`: String - the uniqueId of level for which requested challenge is assinged.
        - `order`: Integer - the order number for the given challenge.
        - `deployed`: Boolean - `true` if the challenge is deployed, `false` otherwise.
        - `description`: List&lt;String&gt; - the description for the challenge.
        - `type`: String - the name of requested challenge type.
        - `repeatable`: Boolean - `true` if the challenge is repeatable, `false` otherwise.
        - `maxTimes`: Integer - the maximal completion count for requested challenge.

    !!! failure
        This handler will return an empty map if the `challengeId` has not been provided or if the `challengeId` could not be found in the database.

    !!! example "Code example"
        ```java
        public Map<String, Object> getChallengeDataMap(String challengeId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-data")
                .addMetaData("challenge-name", challengeId)
                .request();
        }
        ```

=== "level-list"
    !!! summary "Description"
        Returns a list of all levels' uniqueIds that are defined in a given world.

    !!! question "Input"
        - `world-name`: String - the name of the world.

    !!! success "Output"
        The output is a `List<String>` containing the list of the uniqueIds of the levels that are defined for the specified world.

    !!! failure
        This handler will return an empty list if the `world-name` has not been provided or if the `world-name` does not exist or is not a gamemode world.

    !!! example "Code example"
        ```java
        public List<String> getChallengeLevels(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "level-data"
    !!! summary "Description"
        Returns a `Map<String, Object>` containing all the information about the requested level.

    !!! question "Input"
        - `level-name`: String - the unique ID of the requested level.

    !!! success "Output"
        The output is a `Map<String, Object>` with the following keys:

        - `uniqueId`: String - the unique ID of the requested level.
        - `name`: String - the display name for the level.
        - `icon`: ItemStack - the item that represents the level in GUIs.
        - `world`: String - the world name where level operates.
        - `order`: Integer - the order number for the given level.
        - `message`: String - the unlock message for given level.
        - `waiveramount`: Integer - the number of challenges that can be left uncompleted, before unlocking.
        - `challenges`: List&lt;String&gt; - the list of assigned challenges' ids.

    !!! failure
        This handler will return an empty map if the `levelId` has not been provided or if the `levelId` could not be found in the database.

    !!! example "Code example"
        ```java
        public Map<String, Object> getChallengeLevelData(String levelId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-data")
                .addMetaData("level-name", levelId)
                .request();
        }
        ```

=== "completed-challenges"
    !!! summary "Description"
        Returns a list of completed challenges' uniqueIds that are defined in a given world and completed by given player.

    !!! question "Input"
        - `player`: UUID - the UUID of the player.
        - `world-name`: String - the name of the world.

    !!! success "Output"
        The output is a `Set<String>` containing the set of the uniqueIds of the challenges that are completed by player for the specified world.

    !!! failure
        This handler will return an empty set if the `world-name` has not been provided or if the `world-name` does not exist or is not a gamemode world.
        This handler will return an empty set if the `player` has not been provided or if the `player` does not exist.

    !!! example "Code example"
        ```java
        public List<String> getCompletedChallenges(UUID playerUUID, String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("completed-challenges")
                .addMetaData("player", playerUUID)
                .addMetaData("world-name", worldName)
                .request();
        }
        ```
