# Level

**Level** lets your players compete to have the top island! Place blocks and increase the island level!

Created and maintained by [tastybento](https://github.com/tastybento).

{{ addon_description("Level") }}

## Installation

1. Place the level addon jar in the addons folder of the BentoBox plugin
2. Restart the server
3. The addon will create a data folder and inside the folder will be a config.yml
4. Edit the config.yml how you want. The config specifies how much blocks are worth (see below)
5. Restart the server if you make a change

## Configuration

Level addon has 4 general configuration things:

- config.yml file contains default addon configuration files.
- blockconfig.yml file contains value for each block.
- rewards.yml file contains the commands run when a weekly or monthly top ten ends.
- /panels/ contains files that manages player GUI's

### config.yml

Config file contains main functions for the addon. 

The latest config.yml can be found [here](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/config.yml).

This section defines a number of overall settings for the add-on.

??? note "disabled-game-modes"
    Allows to specify in which GameModeAddons Level addon should not operate.
    
    Level will NOT hook into these game mode addons.

    Default: `[]`

??? note "log-report-to-console"
    Allows to see a level report if command is executed from console.

    Default: `true`

??? note "concurrent-island-calcs"
    Allows to specify how many island level calculations can be happening at once.

    If your CPU can handle it, you can run parallel island calcs if there are more than one in the queue.

    Default: `1`

??? note "calculation-timeout"
    Allows to specify the amount of minutes when level calculation should be stopped.

    Generally, calculation should only take a few seconds, so if this ever triggers then something is not right.

    Default: `5`

??? note "zero-new-island-levels"
    Allows to specify if starting blocks should be included in island level.

    If true, Level will calculate the starter island's level and remove it from any future level calculations.
    Player level may go into negative values if all starting blocks are removed.
    
    If this is false, the player's starter island blocks will count towards their level.

    Default: `true`

??? note "zero-disabled-game-modes"
    A list of game modes where island levels are not zeroed.

    Zeroing suits void worlds, where the only blocks at the start are the starter island. In worlds with generated terrain, such as CaveBlock, give natural blocks a value of 0 for that world in [`blockconfig.yml`](#blockconfigyml) and list the game mode here.

    Islands in a listed game mode are not zeroed when created or reset, and any initial count already stored for them is ignored (it is not deleted). The admin command that sets an island's initial level is not registered for these game modes. Has no effect if `zero-new-island-levels` is `false`.

    ```yaml
    zero-disabled-game-modes:
    - CaveBlock
    ```

    Default: `[]`

??? note "donations-only"
    If true, the island block scan is skipped entirely and the island level is computed only from blocks donated via `/island donate`. This removes the per-recalculation CPU cost of scanning the island.

    `/island level`, `/island top`, `/island value`, and `/island donate` continue to work. `/island detail` is not registered in this mode, since there are no scanned blocks to break down. The top-ten panel's viewer button does not show "Click to view" or open the detail panel.

    The zero-island scan that runs on island creation/reset still runs when `zero-new-island-levels: true`, so the starter-island handicap is recorded into `initialCount` and applied correctly if an admin later turns donations-only off. While donations-only is on, the stored `initialCount` is ignored at `/island level` time, so flipping the mode on for a server with existing islands does not push players to wildly negative levels.

    Default: `false`

??? note "top-ten-periods"
    The periods to track for the weekly and monthly top tens. Options are `DAILY`, `WEEKLY` and `MONTHLY`. See [Weekly and monthly top tens](#weekly-and-monthly-top-tens).

    Each tracked period gets its own view in the `/[player_command] top` panel, its own placeholders and its own section in [`rewards.yml`](#rewardsyml). Use an empty list `[]` to turn them off.

    ```yaml
    top-ten-periods:
    - WEEKLY
    - MONTHLY
    ```

    Default: `[WEEKLY, MONTHLY]`

??? note "top-ten-default-view"
    The view the `/[player_command] top` panel opens with. Players can switch views with the buttons in the panel.

    Options are `ALL_TIME`, `TODAY`, `YESTERDAY`, `THIS_WEEK`, `LAST_WEEK`, `THIS_MONTH` and `LAST_MONTH`. A view for a period that is not listed in `top-ten-periods` falls back to `ALL_TIME`.

    Default: `ALL_TIME`

??? note "login"
    Allows to set that island level is calculated on player login.

    This silently calculates the player's island level when they login.

    Default: `false`

??? note "nether"
    Allows to include nether island in level calculation.

    Warning: Enabling this mid-game will give players with an island a jump island level. New islands will be correctly zeroed.

    Default: `false`

??? note "end"
    Allows to include the end island in level calculation.

    Warning: Enabling this mid-game will give players with an island a jump island level. New islands will be correctly zeroed.

    Default: `false`

??? note "include-chests"
    Allows to include chest content in level calculation.

    Warning: level calculation will be longer and server performance may be affected.

    Default: `false`

??? note "underwater"
    Allows to specify underwater block multiplier.

    If blocks are below sea-level, they can have a higher value. e.g. 2x. 
    Promotes under-water development if there is a sea. Value can be fractional.

    Default: `1.0`

??? note "levelcost"
    Allows to specify value of one island level.

    Default: `100`

    Minimum: `1`

??? note "level-calc"
    Allows to specify the formula for level calculation.

    * blocks - the sum total of all block values, less any death penalty
    * level_cost - in a linear equation, the value of one level

    This formula can include +,=,*,/,sqrt,^,sin,cos,tan,log (natural log). 
    Result will always be rounded to a long integer.

    For example, an alternative non-linear option could be: `3 * sqrt(blocks / level_cost)`

    Default: `blocks / level_cost`

??? note "levelwait"
    Allows to specify cool down between level requests in seconds.

    Default: `60`

??? note "deathpenalty"
    Allows to specify the death penalty.

    How many block values the island will lose per death.
    Default value of 100 means that for every death, the island will lose 1 level (if levelcost is 100).

    Deaths are tracked **per island** by Level itself: only deaths that happen in the island's own space, by one of its members, count against it, and they stay with the island even if that member later leaves. See [How does the death penalty work?](#faq) for the full rules and how this interacts with the game mode's `deaths` settings.

    Set to zero to not use this feature.

    Default: `100`

??? note "sumteamdeaths"
    **Deprecated.** Level always counts every death that occurred on the island, regardless of which member died.

    The setting is read exactly once per island, when Level migrates the legacy per-world death counts from BentoBox on the first calculation after upgrading. If `true`, the migrated count is the sum of all members' old deaths; if `false`, only the owner's. Leave it at whatever value you had when you upgrade so migrated levels match, then ignore it.

    Default: `false`

??? note "shorthand"
    Allows to show shorter island level numbers.

    Shows large level values rounded down, e.g., 10,345 -> 10k

    Default: `false`

### blockconfig.yml

Block config file contains values for blocks.

The latest blockconfig.yml can be found [here](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/blockconfig.yml).

This section defines values for blocks and limits for them. 

!!! tip
    Values in this file supports only integers -> full numbers.

!!! tip
    From 2.33.0, you can change a value without editing this file: `/[admin_command] setvalue <block> <value> [world]` writes it here and reloads the values. See [Commands](#commands).

!!! tip
    The correct material names can be found in Spigot material page. 

    Note: this is latest spigot material list: [MATERIALS](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

??? note "limits"
    This section lists the limits for any particular block. 
    Blocks over this amount are not counted. 
    This limit applies to all game modes and is not world-specific.

    Format: `MATERIAL: NUMBER`

    These limits also apply to **donated** blocks, so a player cannot earn points past a block's cap by donating instead of placing:

    - The level calculation caps each donated block type at its current limit. If you lower a limit after players have donated, only up to the new limit counts.
    - `/[player_command] donate hand`, `/[player_command] donate inv` and the donation panel all check the limit up front, trimming the confirm prompt to the amount that will actually count (with a warning line when trimmed) and refusing outright when everything offered is already at its limit.
    - Limit lookups are case-insensitive, so mixed-case custom block IDs (e.g. Oraxen items) resolve the same limit everywhere.

??? note "blocks"
    This section lists the value of a block in all game modes (worlds). 
    To specific world-specific values, use the next section. 
    Any blocks not listed will have a value of 0. AIR is always zero.

    Format: `MATERIAL: NUMBER`

    Custom blocks from Oraxen, Nexo, ItemsAdder, and CraftEngine are also supported. Use their namespaced ID as the key:

    ```yaml
    blocks:
      mynamespace:my_block: 50
      mynamespace:custom_ore: 3
    ```

    Custom blocks appear in `/level value`, render with their real texture/model data and display name in `/level detail` and the value panel, and can be donated via `/island donate hand`, `/island donate inv`, and the donation panel.

    ItemsAdder items that have no block form, such as tokens, can be listed the same way. They can't be placed, but they can be donated (from 2.32.0).

??? note "worlds"
    List any blocks that have a different value in a specific world. Use the world name, not the game mode name.

    A block uses the value for the world it is in. A block in the nether or end with no value for its own world uses the value for its overworld, then the value in the blocks section. So values for an overworld also apply to its nether and end, unless you list the nether or end world separately.

    Example:

    ```
        worlds:
          AcidIsland_world:
            SAND: 0
            SANDSTONE: 0
            ICE: 0
    ```

    In this example, AcidIsland will use the same values as BSkyBlock for all blocks except for sand, sandstone and ice.

    From 2.32.0, you can also give blocks a different value in the nether or end:

    ```
        worlds:
          bskyblock_world_nether:
            OAK_LOG: 8
    ```

    Here, oak logs in the BSkyBlock nether are worth 8. Oak logs in the BSkyBlock overworld and end keep their usual value. Before 2.32.0, nether and end world entries had no effect.

    The default file gives natural terrain, ores, cave decorations, obsidian and naturally generated spawners a value of 0 in `caveblock-world`, and obsidian a value of 0 in `acidisland_world`. Level never overwrites an existing `blockconfig.yml`, so servers upgraded from before 2.31.0 must copy these sections from the [default file](https://github.com/BentoBoxWorld/Level/blob/master/src/main/resources/blockconfig.yml) themselves. See [What's new in v2.31.0](#changelog).

### rewards.yml

Commands that run when a weekly or monthly top ten ends. Use them to give the winners prizes and to tell them they won. The file is created the first time Level runs.

The latest rewards.yml can be found [here](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/rewards.yml).

??? note "recipients"
    Who the commands run for, for each island that placed:

    - `OWNER` - only the island owner.
    - `MEMBERS` - every island member. The commands run once for each member, so take care with commands that give money or items, and with broadcasts.

    Default: `MEMBERS`

??? note "daily, weekly, monthly"
    List the commands under the period and then the place. A place can be a single place, such as `'1'`, or a range of places, such as `'4-10'`. If more than one entry matches a place, for example `'1'` and `'1-10'`, all of their commands run.

    Commands run as the console. Start a command with `[SUDO]` to run it as the player instead. These placeholders are replaced:

    | Placeholder | Replaced with |
    |---|---|
    | `[player]` | The player receiving the reward |
    | `[owner]` | The island owner |
    | `[rank]` | The place, e.g. `1` |
    | `[gain]` | The levels the island gained in the period |
    | `[period]` | The period that ended, e.g. `2026-11` or `2026-W48` |
    | `[world]` | The world name |

    If a player is offline when the period ends, their commands run the next time they log in.

    The default file only sends messages, so winners are told without being given anything:

    ```yaml
    recipients: MEMBERS

    daily: {}

    weekly:
      '1-10':
        - 'tellraw [player] {"text":"Your island placed #[rank] in the weekly top ten for [period], gaining [gain] levels!","color":"gold"}'

    monthly:
      '1':
        - 'tellraw [player] {"text":"Your island won the monthly top ten for [period], gaining [gain] levels!","color":"gold","bold":true}'
        # Example prize. Remove the # to use it.
        # - 'give [player] minecraft:diamond 10'
      '2-10':
        - 'tellraw [player] {"text":"Your island placed #[rank] in the monthly top ten for [period], gaining [gain] levels!","color":"gold"}'
    ```

### Customizable GUI's

This addon uses BentoBox's customizable GUI templates. We tried to be as simple as possible for customization, however, some features requires explanation.
You can find more information how BentoBox custom GUI's works here: [Custom GUI's](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "How can I customize GUI's"
    The addon creates a new directory under `/plugins/bentobox/addons/level` with a name `panels`

    Currently you can customize 3 GUI's:

    - Top panel: `top_panel` - allows to see top 10 islands.
    - The detail block panel: `detail_panel` - allows to view detailed list block values in game.
    - The block value panel: `value_panel` - allows to view each block value in game.

    Each GUI contains functions that is supported only by itself.

??? question "What does `PREVIOUS`|`NEXT` button type?"
    This button is available in detail_panel and value_panel.
    The PREVIOUS and NEXT button types allows creating automatic paging, when you have more blocks than spaces in GUI.
    These types have extra parameters under data:

    - `indexing` - indicates if button will show page number.

      Example: 
      ```yaml
          icon: tipped_arrow[potion_contents={custom_color:11546150}]
          title: level.gui.buttons.previous.name
          description: level.gui.buttons.previous.description
          data:
            type: PREVIOUS
            indexing: true
          action:
            left:
              tooltip: level.gui.tips.click-to-previous
      ```

??? question "What does `TOP` button type?"
    This button is available in top_panel. It shows island at the top X by island level, or by levels gained in the weekly and monthly views.
    
    The `icon` by default will be `PLAYER_HEAD` with a proper player skin. Enabling it will replace it with specified material.

    `index` in the data field allows to specify which place of Top 10 should be showed in current spot.

    Top panel has 2 implemented actions which funstion requires extra addon:
    
    - `warp` - requires Warps addon. Will be shown only if warp sign exists on players island.
    - `visit` - requires Visit addon. Will be shown only if visiting is allowed on players island.

    Fallback allows to change background icon, when there are no player in top spot.

    Example:
    ```yaml
        #icon: PLAYER_HEAD
        title: level.gui.buttons.island.name
        description: level.gui.buttons.island.description
        data:
          type: TOP
          index: 1
        actions:
          warp:
            click-type: LEFT
            tooltip: level.gui.tips.click-to-warp
          visit:
            click-type: RIGHT
            tooltip: level.gui.tips.right-click-to-visit
        fallback:
          icon: LIME_STAINED_GLASS_PANE
          title: level.gui.buttons.island.empty
    ```

??? question "What does `PERIOD` button type?"
    This button is available in top_panel. It switches the panel to another top ten view. Set the view with `view` in the data field:

    | View | Shows |
    |---|---|
    | `ALL_TIME` | Island levels |
    | `TODAY`, `THIS_WEEK`, `THIS_MONTH` | Levels gained so far in the current period |
    | `YESTERDAY`, `LAST_WEEK`, `LAST_MONTH` | The final standings of the last period that ended |

    The button for the view being shown glows. Buttons for periods not listed in [`top-ten-periods`](#configyml) are hidden. You can move, remove, replace or add these buttons. `[view]` and `[period]` can be used in the button's title and description.

    The default panel has All-time, This week, Last week, This month and Last month buttons along the top row.

    Example:
    ```yaml
        icon: FILLED_MAP
        title: level.gui.buttons.view.name
        description: level.gui.buttons.view.description
        data:
          type: PERIOD
          view: LAST_MONTH
        actions:
          select:
            click-type: unknown
            tooltip: level.gui.tips.click-to-select
    ```

    !!! warning "Upgrading"
        Panel templates are not overwritten when Level is updated. To get these buttons on an existing server, delete `plugins/BentoBox/addons/Level/panels/top_panel.yml` and restart, or add the buttons yourself. Level logs a warning at startup if your `top_panel.yml` has no `PERIOD` buttons.

??? question "What does `VIEW` button type?"
    This button is available in top_panel. It shows viewer island level.

    The `icon` by default will be `PLAYER_HEAD` with a proper player skin. Enabling it will replace it with specified material.
    
    The action `view` allows to see detailed menu of players island.

    Example:
    ```yaml
        #icon: PLAYER_HEAD
        title: level.gui.buttons.island.name
        description: level.gui.buttons.island.description
        data:
          type: VIEW
        actions:
          view:
            click-type: unknown
            tooltip: level.gui.tips.click-to-view
    ```

??? question "What does `BLOCK` button type?"
    This button is available in detail_panel and value_panel. This button shows given material as icon. 

    Example:
    ```yaml
      #icon: STONE
      title: level.gui.buttons.value.name
      description: level.gui.buttons.value.description
      data:
        type: BLOCK
    ```

## Weekly and monthly top tens

As well as the all-time top ten, Level ranks islands by the **levels they gained** each week and month, and optionally each day. New players can compete with established islands without the world being reset, and players who stopped playing drop out of the rankings.

- **Choose the periods** with [`top-ten-periods`](#configyml). Weeks start on Monday and periods use the server's time zone.
- **Players see them** in the `/[player_command] top` panel, using the buttons to switch between all-time, this week, last week, this month and last month. `/[player_command] top last [day|week|month]` opens a finished period's final standings directly.
- **When a period ends**, the final top ten is saved and written to the console, and the commands in [`rewards.yml`](#rewardsyml) run for the islands that placed. If the server was offline when a period ended, this happens the next time it starts.
- **Placeholders** show each period's rankings and the last period's winners, e.g. `%Level_bskyblock_monthly_gain%` and `%Level_bskyblock_last_monthly_name_1%`. See [Placeholders](#placeholders).

??? question "How are gains worked out?"
    Level saves each island's level at the start of every period. An island's gain is its current level minus that saved level, so it changes only when the island's level is calculated. Enable [`login`](#configyml) to calculate levels when players join and keep gains up to date.

    An island's level only changes when it is calculated, so the saved starting level is the level from its last calculation before the period started. Building done near the end of a period counts towards the next period if the island is not calculated until after the period ends.

    Islands that lose levels in a period are not ranked. Islands that cannot be in the all-time top ten, because of the `[gamemode].intopten` permission or `/[admin_command] top remove`, are not in the weekly and monthly top tens either.

??? question "What happens when I upgrade or turn this on?"
    Existing islands start the current period with a gain of 0, not their whole level, so established islands do not get a head start. The rankings fill up as islands are calculated.

    Only the top ten of each finished period is kept.

## Commands

!!! tip
    `[player_command]` and `[admin_command]` are commands that differ depending on the gamemode you are running.
    The Gamemodes' `config.yml` file contains options that allows you to modify these values.
    As an example, on BSkyBlock, the default `[player_command]` is `island`, and the default `[admin_command]` is `bsbadmin`.

=== "Player commands"
    - `/[player_command] top`: access to the top panel. It opens with the view set by [`top-ten-default-view`](#configyml). Requires `[gamemode].island.top` permission.
    - `/[player_command] top last [day|week|month]`: shows the final top ten of the last day, week or month. With no argument it shows the default view if that is a last-period view, otherwise last month. Only tracked periods can be chosen. Requires `[gamemode].island.top` permission.
    - `/[player_command] level`: triggers level calculation for player. Requires `[gamemode].island.level` permission.
    - `/[player_command] value [material]`: allows to check block value. Requires `[gamemode].island.value` permission.
    - `/[player_command] donate`: opens a chest-style GUI to donate blocks directly to your island's level. Donated points survive future level recalculations. Requires `[gamemode].island.level.donate` permission.
    - `/[player_command] donate hand [amount]`: donates the item currently held in the player's hand (or the specified amount of it) directly to island level without opening the GUI. Requires `[gamemode].island.level.donate` permission.
    - `/[player_command] donate inv`: lists every donatable block in the player's inventory with per-material values and a running total, then on confirm donates them all and runs a level recalc. Items with no configured value and non-blocks stay in the inventory. Requires `[gamemode].island.level.donate` permission.

    !!! note
        All three donation paths respect the block `limits` set in [`blockconfig.yml`](#blockconfigyml), and donated points are recalculated from current block values on every recalculation.


=== "Admin commands"
    - `/[admin_command] level <player>`: triggers level calculation for player. Requires `[gamemode].admin.level` permission.
    - `/[admin_command] levelstatus`: shows how many islands are in the queue. Requires `[gamemode].admin.levelstatus` permission.
    - `/[admin_command] sethandicap <player> <number>`: allows to set initial number of island level. Requires `[gamemode].admin.level.sethandicap` permission.
    - `/[admin_command] setvalue <block> <value> [world]`: sets the value of a block in [`blockconfig.yml`](#blockconfigyml) and reloads it, so islands use the new value from their next level calculation. With no world, the value is set in `blocks` for all worlds and the block is removed from every `worlds:` section. With a world, it is set only in that world's section. The command says what it will change and asks you to confirm. Works from the console. Requires `[gamemode].admin.level.setvalue` permission.
    - `/[admin_command] top`: shows the top 10 islands in chat. Requires `[gamemode].admin.top` permission.
    - `/[admin_command] top remove <player>`: allows to remove player from the top. Requires `[gamemode].admin.top.remove` permission.


## Permissions

!!! tip
    `[gamemode]` is a prefix that differs depending on the gamemode you are running.
    The prefix is the lowercased name of the gamemode, i.e. if you are using BSkyBlock, the prefix is `bskyblock`.
    Similarly, if you are using AcidIsland, the prefix is `acidisland`.

=== "Player permissions"
    - `[gamemode].intopten` - (default: `true`) - Lets the player be in top 10 panel.
    - `[gamemode].island.level` - (default: `true`) - Allows player to use the `/[player_command] level` command.
    - `[gamemode].island.top` - (default: `true`) - Allows player to use the `/[player_command] top` command.
    - `[gamemode].island.value` - (default: `true`) - Allows player to use the `/[player_command] value` command.
    - `[gamemode].island.level.details.blocks` - (default: `true`) - Allows player to see detailed list of blocks for island.
    - `[gamemode].island.level.details.spawners` - (default: `false`) - Allows player to see detailed list of spawners for island.
    - `[gamemode].island.level.details.underwater` - (default: `false`) - Allows player to see detailed list of underwater blocks for island.
    - `[gamemode].island.level.details.above-sea-level` - (default: `false`) - Allows player to see detailed list of above the sea level blocks for island.
    - `[gamemode].island.level.donate` - (default: `true`) - Allows player to use the `/[player_command] donate` command.

=== "Admin permissions"
    - `[gamemode].admin.level` - (default: `op`) - Let the player use the `/[admin_command] level <player>` command.
    - `[gamemode].admin.levelstatus` - (default: `op`) - Let the player use the `/[admin_command] levelstatus` command.
    - `[gamemode].admin.level.sethandicap` - (default: `op`) - Let the player use the `/[admin_command] sethandicap <player> <number>` command.
    - `[gamemode].admin.level.setvalue` - (default: `op`) - Let the player use the `/[admin_command] setvalue <block> <value> [world]` command.
    - `[gamemode].admin.top` - (default: `op`) - Allows the access to `/[admin_command] top` command.
    - `[gamemode].admin.top.remove` - (default: `op`) - Allows the access to `/[admin_command] top remove <player>` command.

??? question "Something is missing?"
    You can find the comprehensive list of permissions in the [addon.yml](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/addon.yml) file of this addon.  
    If something is indeed missing from the list below, please let us know!


## Placeholders

{{ placeholders_source(source="Level") }}

## FAQ

??? question "Can you add a feature X?"
    Please add it to the list [here](https://github.com/BentoBoxWorld/Level/issues).

??? question "How does the death penalty work?"
    Level keeps its own death record for every island, separate from BentoBox's per-player death counter. The rules are:

    - A death counts against an island only if it happens **inside that island's space** and the player who died is a **member** of it. Dying in another world, or while visiting someone else's island, counts for nothing.
    - **Joining a team carries nothing over.** A new member's earlier deaths stay with their own island, so inviting a player who has died a lot does not drop the team's level.
    - **Leaving or being kicked does not restore the level.** The departed member's deaths on that island are kept as an anonymous count, so the handicap never drops just because a frequently-dying member left. Leaving and rejoining does not double count.
    - **Island reset or deletion** clears the island's death record.
    - The handicap is `deaths × deathpenalty` block values, subtracted before the `level-calc` formula runs.
    - The admin level report (`/[admin_command] level <player>`) breaks the handicap down per member by name, with a separate line for deaths by former members or migrated from the old per-world counter.

    **Game mode `deaths` settings.** Each game mode's `config.yml` has a `deaths` block. Only two of its settings affect island levels:

    | Setting | Effect on Level |
    |---|---|
    | `counted` | Master switch. If `false`, Level records no deaths at all. |
    | `max` | Caps how many deaths each member can contribute to an island's penalty. |
    | `team-join-reset` | None. Only affects BentoBox's own counter and the `%[gamemode]_deaths%` placeholder. |
    | `reset-on-new-island` | None. Level clears an island's own record on reset or deletion. |

    **Admin deaths commands.** The game mode's `/[admin_command] deaths set|add|remove|reset <player>` commands also change the player's deaths on **every island they are a member of** in that game mode. Islands where they are only trusted or coop are not changed.

    - **add** adds to the player's count on the island, up to `deaths.max`.
    - **remove** takes from the player's own count first, then from the island's anonymous deaths (former members or migrated). The total never goes below 0.
    - **set** and **reset** set the player's count and also **clear the island's anonymous deaths**. Other current members' counts are not changed. Use `add` or `remove` to change only one player's count.

    On v2.29.0, or on a BentoBox older than 3.23.3, these commands only change BentoBox's own counter and do not affect levels.

    **Upgrading from an earlier version.** Existing death counts are migrated once per island the first time it is calculated, a member dies on it, or a member leaves. The migrated value reproduces what the old formula would have computed at that moment (using `sumteamdeaths`), so island levels do not change on upgrade.

??? question "How to make that `level-cost` increases after each level?"
    The `level-cost` setting is a fixed value and cannot be made to increase iteratively per level, because BentoBox calculates island levels by applying a single formula to the total block count — not by iterating level by level.

    The way to achieve increasing level costs is to use the `level-calc` formula. For example, to make each level 50% harder to reach than the previous one (i.e., level 1 costs 100 blocks, level 2 costs 150, level 3 costs 225, etc.), the formula is:

    `level-calc: 2.4661 * log(blocks) - (2.4661 * log(level_cost) - 1)`

    where `level_cost` is the number of blocks required to reach level 1.

    Here's the graph for that progression:

    ![template](https://user-images.githubusercontent.com/4407265/212771452-edc943fe-c861-4ba1-b581-8ec987e52f94.png){: loading=lazy }

    !!! warning
        This formula begins to asymptote around level 25 — reaching level 26 or 27 requires an extremely large number of blocks, which may cause most players to converge on the same maximum level over time. Consider this when choosing your progression curve.

    **Deriving a custom formula**

    To build a formula tailored to a specific progression curve:

    1. Create a table of target levels and their corresponding block costs in a spreadsheet (e.g., Excel or Google Sheets).
    2. Plot an X/Y graph of the table.
    3. Right-click the graph and add a trend line. Choose the approximation type (linear, logarithmic, exponential, etc.) that best fits the curve, then enable "Display equation on chart".
    4. In the resulting equation, substitute `blocks` for `x` and use that as the `level-calc` value.

    For example, the 50% progression above was derived this way and yields:

    `level-calc: 2.4661 * log(blocks) - 10.357`

    ![template](https://user-images.githubusercontent.com/4407265/212773894-6f635ed4-f337-4936-b50f-3b616b6bf041.png){: loading=lazy }
    ![template](https://user-images.githubusercontent.com/4407265/212773929-b51ae6b3-5df3-43ae-b35f-bc6fcb42d78f.png){: loading=lazy }



## Changelog

??? note "What's new in v2.23.0"
    **Released:** 2026-02-21

    - **Oraxen and Nexo furniture/custom block support.** Level can now count Oraxen furniture mechanics and Nexo custom blocks and furniture towards island level. These integrations are in beta — enable them if you have either plugin installed.
    - New per-block placeholders: `[gamemode]_island_count_<block>` (count of a specific block on the island), `[gamemode]_island_value_<block>` (value of a block type), and `[gamemode]_island_limit_<block>` (configured block limit). Block keys use underscores, e.g. `_island_count_minecraft_stone`.

    [Release v2.23.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.23.0)

??? warning "What's new in v2.24.0 — action required"
    **Released:** 2026-04-12

    - **Block donation system.** Players can now permanently donate blocks to their island's level via `/[player_command] donate` (GUI) or `/[player_command] donate hand [amount]` (quick donate from hand). Donated points are stored per-island and re-added after every level recalculation.
    - New `ISLAND_BLOCK_DONATION` protection flag controls who can donate. Default is owner-only; can be extended down to Member rank.
    - New **DONATED** tab in `detail_panel.yml` showing the island's donation history.
    - New `island_members` variable available in the `level-cost` formula for handicapping larger teams.
    - Admin level report now includes a donated-blocks breakdown.
    - All locale files migrated to MiniMessage formatting.
    - 🆕 Russian (`ru.yml`) locale added.
    - Top ten ordering fix under concurrent writes.
    - Block icons for hanging signs, vines, and cave vines now render correctly.

    🔺 **Delete `plugins/BentoBox/addons/Level/panels/detail_panel.yml`** before restarting so the new DONATED tab template is generated. The file is not overwritten on upgrade.

    🔡 **Regenerate locale files** if you have customisations — the old `&` color codes are no longer valid.

    [Release v2.24.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.24.0)

??? note "What's new in v2.25.0"
    **Released:** 2026-04-26

    - **CraftEngine custom block support.** CraftEngine blocks are now counted during island level calculations. Add them to `blockconfig.yml` using their namespaced IDs (e.g. `mynamespace:my_block: 50`). Requires BentoBox 3.15.0+. CraftEngine can be disabled with `disabled-plugin-hooks: [CraftEngine]` in `config.yml`.
    - **Localizable `hand` keyword.** The `hand` argument in `/island donate` and `/island value` is now translatable via a new `island.donate.hand.keyword` locale key. English `hand` is always accepted as a fallback.
    - 🔡 All 16 non-English locale files updated to include missing keys.
    - 🔡 Ukrainian locale now fully translated.

    🔡 **Regenerate locale files** to pick up the new `island.donate.hand.keyword` key.

    [Release v2.25.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.25.0)

??? note "What's new in v2.26.0"
    **Released:** 2026-05-04

    - **Configurable donation panel.** The donate GUI is now fully template-driven via a new `panels/donation_panel.yml`, matching the value, detail, and top-ten panels. Admins can resize the panel from 1 to 6 rows, relocate the four named buttons (`INFO`, `CANCEL`, `PREVIEW`, `CONFIRM`), swap their icons, and add decorative items. The donation grid auto-fills every cell that isn't a border or named button.
    - `force-shown: [1,2,3,4]` controls how many rows the panel uses (1–6 supported). The four required buttons are placed by `data.type`. If the template is missing or any required button is absent, the panel falls back to the previous hardcoded 4-row layout.
    - 🐛 Decorative template items now actually render in the inventory; the custom `title:` on the donation panel is now respected; `force-shown` is parsed as a list (consistent with other panel YAMLs).
    - No API breaks, no locale changes, no `config.yml` migrations.

    ⚙️ **Donation panel layout.** A new `panels/donation_panel.yml` is shipped on first launch — leave it alone to keep the 2.25.0 layout, or edit it to customise.

    [Release v2.26.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.26.0)

??? warning "What's new in v2.27.0 — action required"
    **Released:** 2026-05-13

    🔺 **Requires BentoBox 3.16.0 or later.** This release bumps the `api-version` in `addon.yml` to `3.16.0` and depends on the new `CraftEngineHook.getItemId` / `getItemStack` helpers. Older BentoBox versions will refuse to load the addon.

    - ⚙️ **Donations-only mode.** New `donations-only` option in `config.yml` (default `false`). When `true`, the per-recalculation chunk scan is skipped entirely and the island level is computed from donated points alone using the configured `level-calc` formula. `/island detail` is not registered in this mode and the top-ten viewer button stops opening the detail panel. The stored `initialCount` is ignored at `/island level` time, so flipping the mode on for a server with existing islands does not push players to wildly negative levels.
    - 💎 **`/island donate inv` — donate everything from inventory.** New confirmable `inv` subcommand: lists every donatable block in the player's inventory with per-material values and a running total, then on confirm donates them all and runs a level recalc. Items with no configured value and non-blocks stay in the inventory. Tab-complete now suggests `hand` / `inv` for the first arg, and the held-item count after `hand`.
    - 🧱 **Custom block support across value, detail, and donate menus.** Oraxen, Nexo, ItemsAdder, and CraftEngine custom blocks are no longer filtered out of `/level value` or rendered as nameless PAPER icons in `/level detail`. The value panel and details panel look up the real custom-block `ItemStack` from each plugin's registry, so the configured texture/model data and display name are preserved. `/island value hand` on a held custom item now reports the configured value and display name. Donation paths (`/island donate hand`, `/island donate inv`, the donation panel) accept custom-block items and record donations under the custom ID.
    - 🐛 **Negative progression fix.** Non-linear `level-calc` formulas (e.g. `3 * sqrt(blocks / level_cost)`) no longer dip below zero between levels. Thanks @msmith-codes!
    - ⚡ **Performance.** `tidyUp()` no longer walks up to 10M points linearly on the primary thread when computing point boundaries — the forward and backward scans now use binary search (~23 iterations instead of millions).

    🔡 **Locales updated.** All 18 shipped locales gained new `island.donate.inv.*` keys (`keyword`, `confirm-header`, `confirm-line`, `confirm-total`). If you have customised locale files in `plugins/BentoBox/addons/Level/locales/`, copy the new `donate.inv` block into them or the new `/island donate inv` flow will show raw keys.

    [Release v2.27.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.27.0)

??? warning "What's new in v2.28.0 — action required"
    **Released:** 2026-07-28

    Compatibility: BentoBox API 3.16.0, Minecraft 1.21.x and 26.1.x, Java 21.

    - 🔺 **Donation limits are enforced end-to-end.** Block limits defined in [`blockconfig.yml`](#blockconfigyml) now apply everywhere donations are involved. The level calculation caps each donated block type at its current limit, and `/island donate hand`, `/island donate inv` and the donation GUI all check the limit up front — trimming the confirm prompt to the amount that will actually count, skipping materials already at their cap, and showing a clear "donation limits reached" message instead of a misleading 0-point prompt. Admin level reports cap donated lines at the current limit (marked "capped at N") so they sum to the donated total.
    - **Donated points now follow current block values.** Points are recomputed from the stored donated-blocks map using current (and world-specific) values on every recalculation, so changing a value in `blockconfig.yml` applies retroactively instead of using a stale stored total. The donation GUI's "Currently donated" figure shows the same effective points the level uses.
    - Limit lookups are case-insensitive, so mixed-case custom block IDs (e.g. Oraxen items) resolve the same limit everywhere.
    - Releases now publish automatically to CurseForge and Hangar alongside Modrinth, and Minecraft 26.1.2 was added to the supported versions.

    🔺 **Island levels may drop after upgrading** on servers where players donated past a block's limit — those blocks are now excluded from the level calculation. This is the intended fix, but be ready for questions.

    🔡 **Locales updated.** All 17 shipped locales gained three new keys under `island.donate` (`limit-reached`, `limit-notice`, `limit-reached-all`). If you have customised locale files in `plugins/BentoBox/addons/Level/locales/`, add these keys or the limit warnings will show raw keys.

    !!! note "Dev-build users"
        The experimental per-chunk zeroing engine that appeared in snapshot builds during this cycle was removed before release and is **not** part of 2.28.0. Stable-release users are unaffected.

    [Release v2.28.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.28.0)

??? note "What's new in v2.28.1"
    **Released:** 2026-07-29

    Bug-fix release — drop-in replacement for 2.28.0, with no locale, config or panel changes.

    - 🐛 **The value panel's search button no longer stacks duplicate chat prompts.** Every click started another 90-second "Please enter a search value" conversation. If the first prompt was not visible — for example when a chat-managing plugin such as CMI swallowed it — players clicked repeatedly, stacking conversations that later replayed as alternating `Conversation cancelled!` / `Please enter a search value` spam with the GUI re-opening each time. The search input now repeats the question when a conversation is already pending instead of queueing a second one.

    [Release v2.28.1](https://github.com/BentoBoxWorld/Level/releases/tag/2.28.1)

??? warning "What's new in v2.29.0 — behaviour change"
    **Released:** September 2026

    Compatibility: BentoBox API 3.16.0, Minecraft 1.21.x and 26.1.x, Java 21.

    - 🔺 **Deaths are now tracked per island.** Level no longer reads BentoBox's per-player, per-world death counter when calculating. A death counts only if it happens in the island's own space and the player is a member; joining a team carries nothing over; deaths of members who later leave stay with the island; island reset clears the record. This fixes team levels collapsing when a player with a long death history was invited, and bouncing back when they were kicked. See [How does the death penalty work?](#faq).
    - ⚙️ **`sumteamdeaths` is deprecated.** It is read once per island to migrate the old count and otherwise ignored. Existing levels do not change on upgrade.
    - 🔺 The game mode's `team-join-reset` and `reset-on-new-island` settings, and the `/[admin_command] deaths` commands, no longer influence levels. `counted` and `max` still do.
    - The admin level report lists deaths per member by name, plus a line for former-member and migrated deaths.
    - 🐛 Opening the details panel from the top-ten panel's View button without an island no longer throws an error.
    - 🐛 The value panel no longer errors on a malformed block key when building an icon.
    - 🆕 Traditional Chinese (`zh-TW`) locale added. Thanks @qwe664!

    [Release v2.29.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.29.0)

??? warning "What's new in v2.30.0 — admin deaths commands change island deaths"
    **Released:** 2026-10-31

    Compatibility: BentoBox API 3.16.0 (3.23.3+ needed for the deaths commands), Minecraft 1.21.x and 26.1.x – 26.3, Java 21.

    - 🔺 **`/[admin_command] deaths` commands work on island levels again.** In 2.29.0 they only changed BentoBox's counter, so an admin could set a player to 0 deaths and `/[player_command] level` still showed the old number. `set`, `add`, `remove` and `reset` now apply to every island the player is a member of. See [How does the death penalty work?](#faq).
    - 🔺 **`set` and `reset` clear former members' deaths.** Running either on any member of a team island also clears deaths left by former members and deaths migrated from before 2.29.0.
    - 🔺 **Needs BentoBox 3.23.3 or later.** On an older BentoBox, Level logs a note at startup and behaves as in 2.29.0.
    - ⚙️ The `deathpenalty` comment in `config.yml` describes this. The setting itself has not changed.
    - Built and tested against Paper 26.3; Minecraft 26.2 and 26.3 are listed as supported.

    [Release v2.30.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.30.0)

??? warning "What's new in v2.31.0 — CaveBlock servers must edit blockconfig.yml"
    **Released:** 2026-11-22

    Compatibility: BentoBox API 3.16.0 (3.23.3+ needed for the deaths commands), Minecraft 1.21.x and 26.1.x – 26.3, Java 21.

    - ⚡ **Level scans no longer generate chunks.** A scan skips any chunk that has never been generated. Before this, the first scan of a new CaveBlock island tried to generate its whole 2000 × 2000 block area, ran past the 5 minute `calculation-timeout` and held up every other island's scan. [#464](https://github.com/BentoBoxWorld/Level/pull/464)
    - ⚡ **Chunks are loaded in parallel,** 100 at a time. On a test server, a scan of 2,927 generated chunks dropped from over a minute to about 10 seconds. [#465](https://github.com/BentoBoxWorld/Level/pull/465)
    - ⚙️ **New setting `zero-disabled-game-modes`** (empty by default) switches zeroing off for the game modes you list. See [config.yml](#configyml).
    - 🔺 **New default block values.** In `caveblock-world`, natural terrain, all ores, cave decorations, bubble columns, naturally generated spawners and obsidian are worth 0. In `acidisland_world`, obsidian is worth 0. Blocks from generated structures such as mineshafts keep their value. These values are only written to a **new** `blockconfig.yml`.
    - 🐛 A player asking for their own level during the cooldown is refused before the command runs, so it is no longer counted as a bad-arguments error.

    🔺 **If you run CaveBlock, edit `plugins/BentoBox/addons/Level/blockconfig.yml` before players run `/cb level`:**

    1. Replace the `caveblock-world` section under `worlds:` with the one from the [default blockconfig.yml](https://github.com/BentoBoxWorld/Level/blob/master/src/main/resources/blockconfig.yml). At the default protection range of 1000, scans could not finish before this release, so islands show level 0. They now finish, and with the old values they count all the natural terrain in the cave.
    2. Add `CaveBlock` to `zero-disabled-game-modes` in `config.yml`. Islands zeroed under the old values have an initial count that includes natural terrain, which would hold levels down once that terrain is worth 0.

    CaveBlock levels and the top ten will change either way. Deepslate, ores, obsidian and the other listed blocks earn nothing in CaveBlock, including ones a player places. With zeroing off, blocks from generated structures already in a cave (rails, planks, fences, chests) start to count.

    **AcidIsland (optional):** add `obsidian: 0` under `acidisland_world`. Islands lose 10 points for each obsidian block on them.

    Other game modes are not affected.

    [Release v2.31.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.31.0)

??? warning "What's new in v2.32.0 — weekly and monthly top tens; requires BentoBox 3.25.0 and Java 25"
    **Released:** 2026-12-04

    Compatibility: BentoBox API 3.25.0+, Minecraft 1.21.5 – 26.3, Java 25.

    - 🏆 **Weekly and monthly top tens.** Alongside the all-time top ten, islands are ranked by the levels they gained this week and this month, so new players can compete with established islands. `/[player_command] top` has buttons for All-time, This week, Last week, This month and Last month, and `/[player_command] top last [day|week|month]` shows a finished period's final standings. Reward commands in the new `rewards.yml` run for the winners when a period ends. See [Weekly and monthly top tens](#weekly-and-monthly-top-tens), [`rewards.yml`](#rewardsyml) and the new placeholders. [#471](https://github.com/BentoBoxWorld/Level/pull/471), [#473](https://github.com/BentoBoxWorld/Level/pull/473)
    - 🌋 **Block values for the nether and end.** A `worlds:` entry for a nether or end world in `blockconfig.yml` used to have no effect. Now each block uses the value for the world it is in, and a nether or end world with no entry uses its overworld's values. See [`worlds`](#blockconfigyml). [#472](https://github.com/BentoBoxWorld/Level/pull/472)
    - 💎 **ItemsAdder items that can't be placed can be donated.** [#470](https://github.com/BentoBoxWorld/Level/pull/470)
    - 💬 **Text input uses BentoBox prompts.** The block value search opens a dialog where the server supports it, and asks in chat otherwise. Set `island.dialogs.prompts: false` in BentoBox's `config.yml` to keep it in chat. `level.conversations.prefix` and `cancel-string` are no longer used. [#467](https://github.com/BentoBoxWorld/Level/pull/467)
    - `plugin.yml` lists BentoBox as a dependency, so a jar put in `plugins/` by mistake gets a clear message. [#469](https://github.com/BentoBoxWorld/Level/pull/469)

    🔺 **BentoBox 3.25.0 and Java 25 are required.** Update BentoBox first.

    🔺 **Delete `plugins/BentoBox/addons/Level/panels/top_panel.yml` and restart** to get the new top ten buttons, or add the `PERIOD` buttons to your own copy. Until then, Level logs a warning and the panel shows only the all-time ranking.

    ⚙️ **New config options** `top-ten-periods` and `top-ten-default-view` are added automatically, and `rewards.yml` is created on first start. To turn off weekly and monthly top tens, set `top-ten-periods: []`.

    🔺 **Rewards and permissions.** Islands whose owners lack `[gamemode].intopten`, or that were removed with `/[admin_command] top remove`, are left out of the weekly and monthly top tens too. With `recipients: MEMBERS`, reward commands run once for each member, so take care with commands that give money or items.

    ⚙️ **Nether and end entries in `blockconfig.yml` now take effect.** If you added them before, check their values.

    🔡 **Locales:** new keys for the top ten views and `top last` are added to all 18 bundled locales.

    [Release v2.32.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.32.0)

!!! note "What's new in v2.33.0 — set block values in game"
    **Released:** 2026-12-16

    Compatibility: BentoBox API 3.25.0+, Minecraft 1.21.5 – 26.4, Java 25.

    - 🧱 **Set block values in game.** `/[admin_command] setvalue <block> <value> [world]` changes a block's value in `blockconfig.yml` from in game or the console, without editing the file. With no world, the value applies to all worlds and the block is removed from every `worlds:` section. With a world, only that world's section changes. The command says what it will do and asks you to confirm, and islands use the new value from their next level calculation. New permission `[gamemode].admin.level.setvalue` (default `op`). See [Commands](#commands). [#478](https://github.com/BentoBoxWorld/Level/pull/478)
    - 💎 **ItemsAdder icons** for items that can't be placed show correctly again in the value and details panels. [#475](https://github.com/BentoBoxWorld/Level/pull/475)
    - 🇫🇷 **French translation** reviewed. [#477](https://github.com/BentoBoxWorld/Level/pull/477)
    - **Minecraft 26.4** is supported. Its new blocks are added to `blockconfig.yml` with a value of 1. [#476](https://github.com/BentoBoxWorld/Level/pull/476)

    🔡 **Locales:** the `setvalue` messages are in English and French; other languages show them in English.

    No panel or `config.yml` changes.

    [Release v2.33.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.33.0)

## Translations

{{ translations("Level") }}



## API

Other plugins can access the Level addon data directly. However, addon requests are still a good solution for a plugins that do not want to use too many dependencies.

### Maven Dependency
Level provides an API for other plugins. This covers Level 2.8.1 and onwards.

!!! note
    Add the Level dependency to your Maven POM.xml:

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
                <artifactId>level</artifactId>
                <version>2.8.1</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```
Use the latest Level version.

Then you can obtain the level for a player by asking Level once you have the world that the island is in and confirming that the player is the owner of an island in that world.

The JavaDocs for Level can be found [here](https://ci.codemc.io/job/BentoBoxWorld/job/Level/ws/target/apidocs/index.html).

### Events

=== "IslandLevelCalculatedEvent"
    !!! summary "Description"
        Event that is triggered when player level is calculated.

        Link to the class: [IslandLevelCalculatedEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/IslandLevelCalculatedEvent.java)

    !!! question "Variables"
        - `Island island` - the island object.
        - `UUID targetPlayer` - id of the player who calculated level.
        - `Results results` - the calculated island results.
        
    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCalculated(IslandLevelCalculatedEvent event) {
            UUID user = event.getTargetPlayer();
            Island island = event.getIsland();
            Results results = event.getResults();
            
            // death handicap from results.
            int deathHandicap = event.getDeathHandicap();

            // the island initial level from results.
            long initialLevel = event.getInitialLevel();
            
            // the island level from results.
            long level = event.getLevel();

            // this will overwrite island level to 100.
            event.setLevel(100);
            
            // number of points required to next level
            long pointsToNextLevel = event.getPointsToNextLevel();

            // the report text from results.
            List<String> report = event.getReport();
        }
        ``` 

=== "TopTenPeriodEndedEvent"
    !!! summary "Description"
        Event that is triggered when a weekly or monthly top ten ends, before the commands in rewards.yml run. If the period ended while the server was offline, the event is fired when the server starts, and may be fired asynchronously.

        Link to the class: [TopTenPeriodEndedEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/TopTenPeriodEndedEvent.java)

    !!! question "Variables"
        - `World world` - the game mode world.
        - `TopTenPeriod period` - `DAILY`, `WEEKLY` or `MONTHLY`.
        - `String periodId` - the period that ended, e.g. `2026-11` or `2026-W48`.
        - `List<PeriodTopTen.Entry> ranking` - the final top ten, first place first. Each entry has the island ID, owner UUID, owner name and levels gained.

    !!! example "Code example"
        ```java
        @EventHandler
        public void onPeriodEnded(TopTenPeriodEndedEvent event) {
            if (event.getPeriod() == TopTenPeriod.MONTHLY && !event.getRanking().isEmpty()) {
                PeriodTopTen.Entry winner = event.getRanking().get(0);
                // winner.ownerName(), winner.owner(), winner.islandId(), winner.gain()
            }
        }
        ```

=== "IslandPreLevelEvent "
    !!! summary "Description"
        Event that is triggered before player level is calculated.

        Link to the class: [IslandPreLevelEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/IslandPreLevelEvent.java)

    !!! question "Variables"
        - `Island island` - the island object.
        - `UUID targetPlayer` - id of the player who calculated level.
        
    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.LOW)
        public void beforeLevelCalculated(IslandPreLevelEvent event) {
            UUID user = event.getTargetPlayer();
            Island island = event.getIsland();
        }
        ```

### Addon Request Handlers

***This API is no longer needed*** because Level is now loaded as a Bukkit Plugin so its methods can be accessed directly. The JavaDocs for Level can be found [here](https://ci.codemc.io/job/BentoBoxWorld/job/Level/ws/target/apidocs/index.html). If you want a player's level for example, you can get it directly from the LevelsManager class methods. However, this documentation is being kept for legacy reasons.

More information about addon request handlers can be found [here](/en/latest/BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons/)

=== "island-level"
    !!! summary "Description"
        Returns the level of this player's island in the given world.

    !!! question "Input"
        - `world-name`: String - the name of the world.
        - `player`: UUID - the UUID of the player.

    !!! success "Output"
        The player's island level or `0L` if the input was invalid or if this player does not have an island in this world.

    !!! failure
        This handler will return `0L` if the `world-name` has not been provided or if the `world-name` does not exist or is not a gamemode world.

    !!! example "Code example"
        ```java
            /**
             * Returns the level of this player's island in the given world.
             * @param playerUUID UUID of the player, not null.
             * @param worldName Name of the world (Overworld) the island is in, not null.
             * @return the player's island level or {@code 0L} if the input was invalid or
             *         if this player does not have an island in this world.
             */
            public long getIslandLevel(UUID playerUUID, String worldName) {
                return (Long) new AddonRequestBuilder()
                    .addon("Level")
                    .label("island-level")
                    .addMetaData("world-name", worldName)
                    .addMetaData("player", playerUUID)
                    .request();
            }
        ```

=== "top-ten-level"
    !!! summary "Description"
        Returns the players whose island they own is in the Top 10 mapped to the level of their island.

    !!! question "Input"
        - `world-name`: String - the name of the world.

    !!! success "Output"
        `Map<UUID, Long>` containing the UUIDs of the island owners whose island is in the Top 10, mapped to the level of their island.

    !!! failure
        This handler will return empty map if the `world-name` has not been provided or if the `world-name` does not exist or is not a gamemode world.

    !!! example "Code example"
        ```java
            /**
             * Returns the players whose island they own is in the Top 10 mapped to the level of their island.
             * @param worldName Name of the world (Overworld) the island is in, not null.
             * @return a Map containing the UUIDs of the island owners whose island is in the Top 10, mapped to the level of their island,
             *         or an empty map if the specified world doesn't exist or doesn't contain islands.
             */
            public Map<UUID, Long> getTopTen(String worldName) {
                return (Map<UUID, Long>) new AddonRequestBuilder()
                    .addon("Level")
                    .label("top-ten-level")
                    .addMetaData("world-name", worldName)
                    .request();
            }
        ```
