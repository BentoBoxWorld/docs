# Concurrent Islands

BentoBox lets admins allow players to have more than one island per world. This page explains how it works and some of the implications of allowing it.

## How to enable

By default, players have one island. Raise the number for all game modes with `island.concurrent-islands` in BentoBox's `config.yml`, or for one game mode with `world.concurrent-islands` in its own `config.yml` (`0` uses the BentoBox value). Give individual players a different limit with the `[gamemode].island.number.<n>` permission.

## How to use

### Creation

If players are allowed to make more than one island, then they can do so by using the `create` command, for example:

`/island create`

This operates the same as any other island creation and the player will usually be teleported to the island after it is created.

### Going to islands

Once players have more than one island, they can teleport between them by using the `go` command, for example:

`/island go`

This command will show any named homes that the player has set along with the names of any islands the player has. If the player has named their island using the `setname` command, then it will be in the list, but if they have not, then the island will be listed by the default island name followed by a number, for example "tastybento's island 2". The number of the island may change when the server is restarted, so players should be encouraged to name their islands.

### Setting homes

Players can set the default location of their island by running the `sethome` command. If players have the ability to set multiple homes, then they can set them using the `sethome [home name]` command. The maximum number of homes allowed in the config for the game world is shared across all the islands that the player owns.

### Island transfer

Island ownership can be transferred to other players on the team using the `setowner` command. Ownership cannot be transferred if the recipient is already at their maximum number of concurrent islands.

The cap applies to both `/island team setowner` and `/[admin] team setowner`. To allow more islands for the recipient, raise their `[gamemode].island.number.<n>` permission first.

After `/island team setowner`, the previous owner stays on the island as a Sub-Owner. After the admin command, they stay as a Member.

#### Transferring from the console (admin)

Run in-game, `/[gamemode] admin team setowner <player>` transfers the island the admin is **standing on** and asks for confirmation.

You can also name the island's current owner:

`/[gamemode] admin team setowner <newOwner> <islandOwner>`

Naming the island this way means the admin no longer has to stand on it, so the command works from the **server console** — and therefore from automation such as Skript. When run from the console the confirmation prompt is skipped, because the console cannot answer one.

- `<newOwner>` — the player who becomes the owner. They do **not** need to be online or standing anywhere; any player BentoBox already knows (or a raw UUID) works.
- `<islandOwner>` — the current owner, used only to identify **which** island to transfer. The command transfers the island that player actually owns; if their active island is a team island belonging to someone else, the transfer is refused. If they own more than one island, their **primary/active** island is used.

The concurrent-island cap still applies: if `<newOwner>` is already at their maximum number of islands the transfer is refused, and you must raise their `[gamemode].island.number.<n>` permission (or the world's `concurrent-islands` setting) first. As with the in-game form, the previous owner is demoted to Member of the island rather than removed.

### Teams

- Teams belong to an island and don't span islands.
- By default, a player in a team can't own another island. Set `world.disallow-team-member-islands: false` in the game mode's `config.yml` to let team members have their own islands, in which case players can be members of several teams on different islands.

## Game Mode Support

All game modes support concurrent islands.

## Addon Support

When an addon needs "the player's island" (for a command, a placeholder or a panel), BentoBox gives it the island the player is standing on if they belong to it, and otherwise the island they were last on. So players with several islands should run island commands while standing on the island they mean.

| Addon | With concurrent islands |
|-------|-------------------------|
| Bank | Each island has its own bank account. Money isn't shared between a player's islands. |
| Biomes | Biome purchases and changes apply to one island. |
| Border | Each island has its own border. The border type and colour a player picks are personal, so they apply on all their islands. |
| Challenges | With `store-island-data: true` (the default), progress is kept per island, so each island starts its challenges from scratch. With `false`, progress belongs to the player and is shared by all their islands. Team challenges are always per island. |
| Chat | Island chat goes to the team of the island the player is on. |
| CheckMeOut | A player has one submission per world, not one per island. |
| DeathChest | Chests are tied to the island they were placed on, and are removed when that island is deleted. |
| Greenhouses | Greenhouses belong to the island they are built on. |
| InvSwitcher | Inventories switch per world. With `options.islands.active: true` (the default), a player who owns more than one island also gets separate items on each island. Choose what is kept separate under `options.islands`. |
| IslandFly | Flight works on whichever island the player is on, if their rank there allows it. |
| IslandStats | Statistics are kept per island. |
| Level | Each island has its own level. The Top Ten lists islands, so a player with several islands can appear more than once. |
| Likes | Likes, dislikes and stars are kept per island. |
| Limits | Block and entity counts and limits are per island. |
| MagicCobblestoneGenerator | Unlocked and active generators are kept per island. |
| Upgrades | Upgrade levels are bought and kept per island. |
| Visit | Visit settings are per island. `/visit <player>` goes to the island BentoBox picks for that player, as described above. |
| Warps | A player has one warp sign per world, across all their islands. |

CauldronWitchery, DimensionalTrees, ExtraMobs, FarmersDance and TwerkingForTrees keep no island data, so they work the same however many islands a player has.
