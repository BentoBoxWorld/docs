# Farmers Dance

**Farmers Dance** is simple addon that allows players to dance near any plant for it to grow.

Created and maintained by [BONNe](https://github.com/BONNe).

{{ addon_description("FarmersDance", beta=True) }}

## Installation

1. Place the addon jar in the addons folder of the BentoBox plugin
2. Restart the server
3. Addon will generate config file that you can change.

## Information

The main idea of the addon is to allow faster grow any plant on your island.
The main difference from TwerkingForTrees is that this addon should work on any growable plant, including cactus, pumpkin and mushrooms.

### config.yml

After addon is successfully installed, it will create config.yml file. Every option in this file comes with comments about them. Please check file for more information.
You can find the latest config file: [config.yml](https://github.com/BentoBoxWorld/FarmersDance/blob/develop/src/main/resources/config.yml)

## Permissions

!!! tip
    `[gamemode]` is a prefix that differs depending on the gamemode you are running.
    The prefix is the lowercased name of the gamemode, i.e. if you are using BSkyBlock, the prefix is `bskyblock`.
    Similarly, if you are using AcidIsland, the prefix is `acidisland`.

=== "Player permissions"
    - `[gamemode].farmersdance` - Let the player use dance for growing plants.

    
??? question "Something is missing?"
    You can find the comprehensive list of permissions in the [addon.yml](https://github.com/BentoBoxWorld/FarmersDance/blob/develop/src/main/resources/addon.yml) file of this addon.  
    If something is indeed missing from the list below, please let us know!

## FAQ

??? question "Can you add a feature X?"
    Please add it to the list [here](https://github.com/BentoBoxWorld/FarmersDance/issues).

## Compatibility

- [x] BentoBox 2.4.0 or later
- [x] Minecraft 1.21.4 – 26.4
- [x] Java 21 or later (Minecraft 26.x needs Java 25)

Addon supports all Game mode addons.

## Changelog

??? note "What's new in v1.2.3"
    **Released:** 2026-12-12

    No gameplay changes.

    - Now published for Minecraft 1.21.5 – 26.4, and on CurseForge and Hangar as well as Modrinth.
    - `plugin.yml` now depends on BentoBox: Paper gives a clear message if BentoBox is missing, and BentoBox can move the jar to the addons folder if it was put in `plugins/` by mistake.

    [Release v1.2.3](https://github.com/BentoBoxWorld/FarmersDance/releases/tag/1.2.3)

## Translations

{{ translations("FarmersDance") }}
