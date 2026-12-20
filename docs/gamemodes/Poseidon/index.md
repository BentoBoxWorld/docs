# 🌊 Poseidon

Created and maintained by [tastybento](https://github.com/tastybento).

**Poseidon** is an immersive underwater survival experience for Minecraft. Stranded after a mysterious shipwreck, you awaken with the uncanny ability to breathe underwater—but there's a catch. Like a shark, you must keep moving to survive.

Welcome to a world where the ocean is both your sanctuary and your greatest threat. From deep-sea ruins to glowing coral cities, Poseidon challenges you to survive, build, and explore in a realm where the sea is your only constant—until you dare to set foot on the dreaded, burning land above.

## 🐚 Features

- 🧭 **Survival Reimagined**: Keep moving to stay alive. Stillness invites danger.
- 🏰 **Underwater Realm Building**: Construct coral-covered castles and aquatic cities in the deep.
- ⚔️ **Challenging Encounters**: Face relentless drowned, sea monsters, and secrets buried beneath.
- 🌋 **The Water-Filled Nether**: Discover a submerged version of the underworld.
- 📖 **Lore-Driven Challenges**: Complete multi-level quests and unlock mysterious books that expand Poseidon's world.
- 🏝️ **Custom Starter Islands**: Choose your beginning—simple shipwreck, small monument, or a grand coral-laced domain.

## 🔧 Setup Instructions

> Recommended: Install alongside the [BentoBox Challenges Addon](https://github.com/BentoBoxWorld/Challenges) for full Poseidon functionality.

1. **Download and install the Poseidon addon.**
2. **Place it in your `/plugins/BentoBox/addons/` folder.**
3. **Start your server** – new worlds for Poseidon will be generated automatically.
4. **Let pre-generation run.** It only works when no players are online. The more chunks that are pre-generated, the better the performance.
5. **Log in and configure challenges**:
    - Use `/padmin challenges`
    - Click the 🕸️ web icon to download the **Poseidon Challenges**
6. **Choose a starting island**:
    - Shipwreck with coral
    - Shipwreck with a small monument
    - Shipwreck with both small and large monuments
    - Customize islands using `/padmin bp`
7. **(Optional)** Tweak `config.yml` or use the admin settings GUI.
    - Major changes may require deleting the database and resetting worlds.

## ⚠️ Notes

- The End world is currently **underdeveloped**.
- Lag may occur if islands are not pre-generated. Allow pre-gen to complete before inviting players.

## ✅ Compatibility

| Feature             | Supported                         |
|---------------------|------------------------------------|
| Minecraft Version   | ✅ 1.21.5 – 26.4 (not compatible with older versions) |
| BentoBox Version    | ✅ 3.2.3 or later                  |
| Java Version        | ✅ Java 21 (Minecraft 26.x needs Java 25) |

## Player command

The default player command is `/poseidon` or `/po` for short.

## Config.yml

The config.yml file is similar to other GameModes in that there is a section specially for Poseidon settings, and then more generic world and island settings. In Poseidon, islands are called realms. The unique Poseidon settings are:

```
poseidon:
  air-effect:
    # The time a player can be out of the water without suffering in seconds.
    grace-period: 3
    # Damage per second from being in the air.
    damage: 2
    # The time drinking water will prevent damage from air in seconds. Drinking water is the same as drinking a water breathing potion.
    water-effect-time: 30
  # Chance that water mobs will ignore posiedon's children. In percent.
  # Makes game easier..
  water-mob-ignore: 50
```

## Permissions

Permissions can be found [here](Permissions).

## Commands

Commands can be found [here](Commands).

## Placeholders

Placeholders can be found [here](Placeholders).

## Changelog

??? note "What's new in v1.1.2"
    **Released:** 2026-12-12

    Compatibility: BentoBox API 3.2.3+ · Minecraft 1.21.5 – 26.4 · Java 21 (Minecraft 26.x needs Java 25). On Paper 26.4, read the [world generation warning](../../BentoBox/Release-Notes.md) first.

    - 🏠 **Players can manage their homes.** `/po homes`, `/po renamehome` and `/po deletehome` worked only for operators. Their permissions (`poseidon.island.homes`, `.renamehome` and `.deletehome`) now default to everyone. To keep them operator-only, negate them in your permissions plugin.
    - `config.yml` comments now say which `deaths` settings affect realm levels with Level 2.29.0 and later. No settings changed.
    - Now published on CurseForge and Hangar as well as Modrinth.
    - `plugin.yml` now depends on BentoBox: Paper gives a clear message if BentoBox is missing, and BentoBox can move the jar to the addons folder if it was put in `plugins/` by mistake.

    [Release v1.1.2](https://github.com/BentoBoxWorld/poseidon/releases/tag/1.1.2)

??? note "What's new in v1.1.1"
    **Released:** 2026-06-28

    Bug-fix release — drop-in replacement, no config or locale changes.

    - 🔺 🐛 **Fixed a server crash during world creation on Peaceful difficulty (Paper 26.2).** The Nether populator tried to spawn monsters (Drowned / Guardian / Elder Guardian), which is not allowed on Peaceful and crashed the chunk system. Monster spawns are now skipped on Peaceful and guarded defensively so world generation can never crash.

    [Release v1.1.1](https://github.com/BentoBoxWorld/poseidon/releases/tag/1.1.1)

## Translations

{{ translations("Poseidon") }}

