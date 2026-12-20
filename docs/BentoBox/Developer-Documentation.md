# Welcome to the BentoBox developer documentation!

BentoBox is a platform plugin that supports a suite of API's for Addons that run on it. The architecture is virtually identical to the Bukkit plugin system. You can create GameModeAddons like BSkyBlock that provide players with your own game mode experience, or you can develop utility Addons, like Warps that enable players to use warp signs in those game modes.

## Pladdons

Due to changes in the way servers operate (remapping of code when beingg loaded), it is now recommended that all Addons now run inside a Bukkit Plugin wrapper, which is provided by BentoBox and called a Pladdon - 
Pladdons = Plugin + Addon. by being a Plugin, they will be correctly remapped when loaded, which is important for servers such a Paper. 

The Pladdon wrapper's job is to generate the Addon instance and supply it any time it is requested via the `getAddon` method.

As a result of Addons being Plugins, they will be listed as such by the server, however they should still be placed in the `Bentobox/Addons` folder. 

# JavaDocs
Javadocs are here: [https://javadocs.bentobox.world](https://ci.codemc.io/job/BentoBoxWorld/job/BentoBox/javadoc/)

The core API package is `world.bentobox.bentobox.api.*`. Methods in those packages are kept as stable as possible over the long term. Methods and classes outside of the api package may change a lot or more frequently.

# Example Addon

@BONNe maintains an example addon here: [https://github.com/BONNePlayground/ExampleAddon](https://github.com/BONNePlayground/ExampleAddon)

# Cancellable player reset events

When a player leaves a team or their island is reset, BentoBox can clear their inventory, ender chest, money, health, hunger and XP, and untame their animals — depending on each game mode's `island.reset.on-leave` settings. Each of these reset actions fires a **cancellable** event **before** it runs, so an addon can veto an individual reset instead of all-or-nothing. If a listener cancels the event, BentoBox skips that action.

These events live in `world.bentobox.bentobox.api.events.player`:

| Event | Fired before |
| --- | --- |
| `PlayerTamedRemovalEvent` | untaming the player's animals |
| `PlayerResetEnderChestEvent` | clearing the ender chest |
| `PlayerResetInventoryEvent` | clearing the inventory |
| `PlayerResetMoneyEvent` | withdrawing the player's balance |
| `PlayerResetHealthEvent` | resetting health |
| `PlayerResetHungerEvent` | resetting hunger |
| `PlayerResetExpEvent` | resetting XP |

All events extend `PlayerBaseEvent` (which implements `Cancellable`) and carry the player UUID, the island, and the world. Listening is standard Bukkit:

```java
@EventHandler
public void onInventoryReset(PlayerResetInventoryEvent e) {
    if (shouldKeepInventory(e.getPlayerUUID())) {
        e.setCancelled(true); // inventory will not be cleared
    }
}
```

Events are constructed and dispatched through a small builder API:

```java
PlayerEvent.builder()
    .reason(PlayerEvent.Reason.INVENTORY_RESET)
    .involvedPlayer(uuid)
    .island(island)
    .world(world)
    .build();
```

This is purely additive — all classes are new and no existing API changed, so 3.17.0 is binary-compatible with existing addons. The [Inventory Switcher addon](../addons/InvSwitcher/index.md) uses these events to protect per-world inventories and balances during resets. See [Release 3.17.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.17.0).

# Modal dialogs

`world.bentobox.bentobox.api.dialogs` wraps Paper's modal dialog system, which requires **Minecraft 26 or later**. Dialogs sit alongside the Panels API: a panel is an inventory the player can click away, a dialog is a modal the player has to answer. Core uses them for command confirmations, the `/island go` destination picker, team invites, and the first-join game-mode chooser.

| Class | Purpose |
| --- | --- |
| `Dialogs` | `Dialogs.isSupported()` — whether this server can show dialogs |
| `DialogBuilder` | Fluent builder: `title`, `body`, `escapable`, `pause`, `confirmation`, `button`, `build` |
| `DialogButton` | A label, an optional tooltip, and a `Consumer<User>` click handler |
| `BBDialog` | The built dialog — `show(User)` to display it |

`title(...)`, `body(...)` and `DialogButton.of(...)` each take either an Adventure `Component` or a `User` plus a locale reference (with optional variables), so dialog text is translated the same way as the rest of your addon. Everything is `Component`-based end to end, so click actions survive.

```java
if (!Dialogs.isSupported()) {
    // Pre-26 server: fall back to your chat or panel flow
    askInChat(user);
    return;
}
new DialogBuilder()
    .title(user, "myaddon.confirm.title")
    .body(user, "myaddon.confirm.body", "[name]", island.getName())
    .confirmation(
        DialogButton.of(user, "myaddon.confirm.yes", u -> doTheThing(u)),
        DialogButton.of(user, "myaddon.confirm.no", u -> u.sendMessage("myaddon.confirm.cancelled")))
    .build()
    .show(user);
```

!!! warning "Always provide a fallback"
    Check `Dialogs.isSupported()` and keep your previous chat or panel behaviour for older servers, exactly as core does. Button click handlers run on the main thread, so they can touch the Bukkit API directly.

See [Release 3.21.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.21.0).

## Dialog forms

A dialog can have input fields. Add them with `DialogBuilder.input(DialogField)` and read what the player entered from the `DialogResponse` passed to a submit button.

| Class | Purpose |
| --- | --- |
| `DialogField` | A field: `DialogField.text(...)`, `number(...)`, `toggle(...)` or `choice(...)`. Each has a key, which may contain only letters, digits and underscores and must be unique in the dialog |
| `DialogButton.submit(...)` | A button whose handler is a `BiConsumer<User, DialogResponse>` |
| `DialogResponse` | The values, by field key: `getText`, `getNumber`, `getInt`, `getBoolean`, `getChoice`. Each returns an `Optional`, empty if there is no such field or the value is of another type |

```java
new DialogBuilder()
    .title(user, "myaddon.edit.title")
    .input(DialogField.text(user, "name", "myaddon.edit.name", current.getName()).maxLength(32))
    .input(DialogField.number(user, "chance", "myaddon.edit.chance", 0, 100, current.getChance()).step(0.5f))
    .input(DialogField.toggle(user, "enabled", "myaddon.edit.enabled", current.isEnabled()))
    .button(DialogButton.submit(user, "general.buttons.save", (u, response) -> {
        current.setName(response.getText("name").orElse(""));
        current.setChance(response.getNumber("chance").orElse(0f));
        current.setEnabled(response.getBoolean("enabled").orElse(false));
    }))
    .build()
    .show(user);
```

`DialogBuilder` also gained `body(ItemStack, Component)` to show an item in the body, `notice(DialogButton)` for a message with a single button, and `afterAction(AfterAction)` to choose what the client does after a click. The existing dialog API is unchanged.

# Paged panels and value pickers

Two additions to the Panels API (`world.bentobox.bentobox.api.panels`) for lists that don't fit in one inventory.

**`PagedPanelBuilder`** builds a `PagedPanel`: a list of any length, shown a page at a time. The bottom row is the control row. Its first and last slots hold the previous and next buttons when there is a page to go to, and the seven slots between take your own fixed controls, such as Back or Add. Turning the page refreshes the open inventory in place.

```java
PagedPanelBuilder b = new PagedPanelBuilder().user(user).name(user.getTranslation("myaddon.list.title"));
things.forEach(t -> b.item(toPanelItem(t)));
b.control(4, backButton).build();
```

**`PickerPanel<T>`** is a paged panel for choosing one value. `PickerPanel.materials(user)`, `entities(user)` and `biomes(user)` are ready-made; `PickerPanel.of(...)` takes any collection. A picker can have a Search button, which asks for text in a dialog and is hidden on servers without dialogs, and can let the player click an item in their own inventory to choose it. Its text is in BentoBox's locale files under `panels.picker`.

```java
PickerPanel.materials(user)
    .title(user.getTranslation("myaddon.pick-block"))
    .filter(Material::isBlock)
    .onPick(m -> { recipe.setIcon(m); openEditor(user); })
    .onCancel(() -> openEditor(user))
    .open();
```

Templated panels also understand two button types without any code, `COMMAND` and `CLOSE`; see [Command and Close buttons](../Tutorials/generic/Customizable-GUI.md#command-and-close-buttons). A panel that registers its own type of the same name keeps its own behaviour.

See [Release 3.24.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.24.0).

# Prompts

`world.bentobox.bentobox.api.prompts` asks a player to type something: a line of text, an id, several lines, a number or a yes/no confirmation. The prompt is shown as a dialog with a text box where the server supports dialogs and `island.dialogs.prompts` is on, and in chat otherwise. Either way the answer is checked, the player is asked again if it is wrong, and the result arrives on the main thread.

| Method | Asks for |
| --- | --- |
| `Prompts.text(user)` | One line of text |
| `Prompts.id(user)` | One line, turned into a string that is safe as a unique id or file name |
| `Prompts.lines(user)` | Several lines, such as a description |
| `Prompts.integer(user, min, max)`, `Prompts.decimal(user, min, max)` | A number in a range |
| `Prompts.confirm(user)` | A yes/no confirmation |

```java
Prompts.text(user)
    .title("myaddon.rename.title")
    .initial(thing.getName())
    .maxLength(32)
    .validate(name -> taken(name) ? user.getTranslation("myaddon.rename.taken") : null)
    .onSubmit(thing::setName)
    .onCancel(() -> panel.open())
    .open();
```

This replaces Bukkit's conversation API, which Paper has deprecated for removal. BentoBox's own conversation classes (`blueprints.conversation.*`, `NamePrompt`, `ConfirmPrompt`) still work but are deprecated for removal.

# Action bar messages

Use the action bar, the line above the hotbar, for progress that updates in place, so it doesn't fill the chat. Added in 3.26.0.

| Method | What it does |
| --- | --- |
| `User.sendActionBar(reference, variables...)` | Shows a translated message in the player's action bar, replacing what was there. Senders that aren't players, such as the console, get an ordinary message |
| `BlueprintPaster.withProgress(user)` | Shows the progress of a paste to that user instead of the island owner |

```java
user.sendActionBar("myaddon.scan.progress", TextVariables.NUMBER, String.valueOf(percent));
```

See [Release 3.26.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.26.0).

# Game mode hooks

Four `GameModeAddon` methods, added in 3.25.0, let a game mode control how islands are started. The defaults keep the old behaviour, so a game mode that doesn't override them is unaffected.

| Method | What it does |
| --- | --- |
| `getNewIslandLocationStrategy(user, bundle, oldIsland)` | Chooses where a new island goes, depending on the chosen bundle. Throw an `IOException` with a locale reference to refuse the island before anything is created. Return `null` for the default strategy |
| `getBundleAvailability(user, bundle, oldIsland)` | Returns `BundleAvailability.available()`, `locked(message)` (shown with the reason, not clickable) or `hidden()`. Create and reset also check it when a bundle is named in the command |
| `getIslandLabel(user, island)` | Names an island that has no name in the go command and the homes panel. Return `null` for the owner's name and a number |
| `getRequestedSettings(addonName)` | Asks another addon to use certain settings in this game mode's worlds, as config paths to values, for example `options.islands.advancements: true` for InvSwitcher |

An addon that accepts requests uses `RequestedSettings.apply(settings, requests, requestable)` to get a copy of its settings with the accepted requests applied, and uses that copy in the requesting game mode's worlds only. The admin's config file is never changed. InvSwitcher and Border accept requests and let admins turn them off in their own `game-mode-requests` config section.

See [Release 3.25.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.25.0).
