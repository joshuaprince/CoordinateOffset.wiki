This guide describes how to configure CoordinateOffset to apply "offsets" to each player.

**Want examples instead? Try [Configuration Examples](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Examples).**

# TL;DR

* The default plugin config **randomizes players' coordinates** the first time they join the server.
* **Offsets never change** for any individual player in the default config. Read below to learn how to change this.
* **Server operators bypass offsets** by default. Control this with permission `coordinateoffset.bypass`.

# The Basics

## Offsets

An **"offset"** is a specific shift of a player's X- and Z-coordinates.

Offsets look like `[x=..., z=...]`. For example, a player named _Player1_ could have offset `[x=1600, z=-128]`. When _Player1_ joins the server, this is what they see:

* _Player1_ spawns at the Overworld spawn point, which is located at `(100, 100)`.
* _Player1_ presses F3. They see that they are at `(-1500, 228)`.
* _Admin2_, who is an operator on the server, has no offset. _Admin2_ teleports to _Player1_. When _Admin2_ presses F3, the they see the "real" coordinates of the world: `(100, 100)`.
* _Player1_ and _Admin2_ both see the same world, and see each other. The only difference is the numbers they see in the F3 menu.

There are many ways to apply and use offsets to achieve a goal for your server. Some goals rely on the exact offset remaining **secret**, either from the player or from all players.

## Offset Providers

An **"offset provider"** is a set of rules that tells CoordinateOffset how to generate offsets for players. These providers include a "class", which describes the general behavior of the offset provider, and various parameters for that class. Here are the offset provider classes included with the plugin:

* **ConstantOffsetProvider**: Always generates the same specific offset that is set in the configuration.
* **RandomOffsetProvider**: Generates a random offset, different for every player. This may be re-rolled on various occasions if the provider is configured to do so.
* **ZeroAtLocationOffsetProvider**: Generates an offset centered on the player's location when the offset generates. This may be regenerated on various occasions if the provider is configured to do so.

**You may define as many offset providers as you want** and apply them based on the player's identity, world, and permissions.

Offset providers are configured in `plugins/CoordinateOffset/config.yml`. A provider does not have any effect until it is applied on a player.

# Global Settings
| Config | Description |
| ------ | ----------- |
| `fixCollision` | If true, the blocks listed (bamboo and dripstone) will be patched to have no server-side collision. This fixes a movement glitch near these blocks described in [#8](https://github.com/joshuaprince/CoordinateOffset/issues/8). If false, the block will not be patched. It is strongly recommended to leave this enabled unless it causes problems, because disabling it makes moving through bamboo and dripstone extremely glitchy while an offset is applied. |
| `bypassByPermission` | If true, players with the `coordinateoffset.bypass` permission will bypass all providers and see their real coordinates. If false, all players are subject to configured offset providers.<br><br>It may be useful to disable this while testing the plugin, since server operators have this permission by default. However, for a live server, you should really enable this and give the permission to admins so they can see where they are and use commands that take coordinates. |
| `obfuscateWorldBorder` | If true, world border packets will be modified so that only nearby "border walls" can be determined. See [here](https://github.com/joshuaprince/CoordinateOffset/wiki/Implications-and-Limitations#world-border) for more details. :warning: **Only turn this off if you understand the implications - you might potentially leak real coordinates!** |
| `obfuscateDebugPropertySubscriptions` | If true, [Minecraft debug properties](https://minecraft.wiki/w/Debug_property) that request extra server-side information will be blocked for all players who have an offset. Some properties like `MC_DEBUG_BRAIN` show data which includes real coordinates. The coordinates in these debug displays are not offsetted. :warning: **Only turn this off if you understand the implications.** |
| `verbose` | Enables extra logging whenever the plugin generates an offset for a player. Use this to confirm which provider is being selected for a player, to debug overrides. |
| `allowUnsafeResetOnDistantTeleport` | This option allows the use of `resetOnDistantTeleport` as a provider option in Random and ZeroAtLocation providers - see [here](https://github.com/joshuaprince/CoordinateOffset/wiki/resetOnDistantTeleport) for why it is considered unsafe. |

# Offset Provider Classes

## ConstantOffsetProvider
The Constant Offset Provider class defines a static offset that all players share. Remember that these numbers will **subtracted** from players' real coordinates.
| Key | Type | Required | Description |
| --- | ---- | -------- | ----------- |
| `offsetX` | integer | yes | The X-component of the offset that will be created from this provider. |
| `offsetZ` | integer | yes | The Z-component of the offset that will be created from this provider. |
| `rememberChangesFromSetCommand` | boolean | no | If true, this provider will store offsets which were applied via `/offset set <x> <z> <player>`. A player who has been targeted with `/offset set` will **not** receive the constant offset. If you're not sure why this would be useful, leave this off. |

:warning: **Both offset values MUST be evenly divisible by 16!** Offsets need to align with chunk boundaries.

## RandomOffsetProvider
The Random Offset Provider class generates a random offset for each player. This random offset can be kept constant for the same player, or re-rolled frequently to prevent coordinates from being useful.
| Key | Type | Required | Description |
| --- | ---- | -------- | ----------- |
| `randomBound` | integer | yes | The maximum possible X or Z value of a randomly-generated offset. Offsets will be within the range `(-randomBound, randomBound)`. May not exceed 30 million in positive or negative directions. |
| `regenerateOnJoin` | boolean | no | If true, each player's random offset will be re-rolled whenever they join the server. |
| `regenerateOnDeath` | boolean | no | If true, each player's random offset will be re-rolled whenever they respawn after dying. |
| `regenerateOnWorldChange` | boolean | no | If true, each player's random offset will be re-rolled whenever they enter a different world for any reason (e.g. using a portal, teleporting). |
| `regenerateOnTeleport` | boolean | no | If true, each player's random offset will be re-rolled whenever they teleport within the same world over a distance greater than `minimumTeleportDistance`. |
| `minimumTeleportDistance` | integer | no | Defines the minimum distance in blocks that a player must teleport to have their offset regenerated. Defaults to 256 blocks. |

## ZeroAtLocationOffsetProvider
The Zero at Location Offset Provider class generates an offset equal to the player's coordinates at the moment the offset is generated. This means that a player will see themselves somewhere near coordinates (0, 0) whenever the offset is regenerated, regardless of their real coordinates.
| Key | Type | Required | Description |
| --- | ---- | -------- | ----------- |
| `regenerateOnJoin` | boolean | no | If true, each player's offset will be centered on their starting location whenever they join the server. |
| `regenerateOnDeath` | boolean | no | If true, each player's offset will be centered on their spawn point whenever they respawn after dying. |
| `regenerateOnWorldChange` | boolean | no | If true, each player's offset will be centered where they enter whenever they enter a different world for any reason (e.g. using a portal, teleporting). |
| `regenerateOnTeleport` | boolean | no | If true, each player's offset will be centered on their destination whenever they teleport within the same world over a distance greater than `minimumTeleportDistance`. |
| `minimumTeleportDistance` | integer | no | Defines the minimum distance in blocks that a player must teleport to have their offset regenerated. Defaults to 256 blocks. |

# Applying Offset Providers
After creating or configuring your Offset Providers, they will have no effect until you apply them. There are a few ways to do this:

### Default
Unless otherwise specified, players will use the Offset Provider specified in `defaultOffsetProvider`.

### Configuration Overrides
You can optionally define a list of override rules in the configuration key `offsetProviderOverrides`. Overrides look like this:
```yaml
offsetProviderOverrides:
  - provider: constant
    permission: coordinateoffset.provider.my_custom_permission
    world: world
  - provider: zeroAtLocation
    world: world_nether
    playerUuid: 00000000-0000-0000-0000-000000000000
```
Override rules are processed in the order they are listed in the config. The first override for which **all** optional keys match the offset context will be selected. If no overrides match, the default offset provider will be selected.

| Rule Name | Effect |
| --------- | ------ |
| `provider` | **(Required)** Name of the provider configured in `offsetProviders` that any matches to this rule will use. |
| `world` | Filter this rule to a specific world by name (e.g. `world`, `world_nether`, `world_the_end` by default) |
| `playerUuid` | Filter this rule to only apply to a specific player. You can determine a player's UUID [here](https://mcuuid.net/). |
| `permission` | Filter this rule to only apply players that have a specific permission node. It is **highly recommended** that you define your own permission nodes here with the naming convention `coordinateoffset.provider.something`, and then give those permissions nodes to their intended groups, rather than trying to use a permission node defined by another plugin. |

:warning: Some permission plugins allow permissions to have "context", such as only applying to players in a specific world. If you specify a permission node and give it to players, **do not add context to the permission**. You must use the `world` filter rule in an override to apply different offset providers in different worlds.

<details><summary>Why?</summary><br>

CoordinateOffset needs to calculate a new offset very early in the world-change process so that the server can start sending new chunks to the player. At the point these permission checks run, most permissions plugins have not yet updated their context for that player to the new world. That means that when we ask "does this player have permission X?", the answer will apply to the old world, but the offset we're calculating will apply to the new world. On the other hand, the `world` filter is correctly compared with the world the player is going *to*.

</details>

### Examples
Randomize everyone's offset in the Overworld and Nether, but display real coordinates in The End:
```yaml
defaultOffsetProvider: random
offsetProviderOverrides:
  - provider: disabled
    world: world_the_end
```

Obfuscate most players' coordinates, but allow trusted players to see their real coordinates:
```yaml
defaultOffsetProvider: zeroAtLocation
offsetProviderOverrides:
  - provider: disabled
    permission: coordinateoffset.provider.see_real_coords  # give this permission to the "Trusted" group
```

Only obfuscate coordinates for one player:
```yaml
defaultOffsetProvider: disabled
offsetProviderOverrides:
  - provider: random
    playerUuid: 57d28dac-55f7-4584-97a7-7fb303c01a95
```

Give two opposing factions different offsets that players within the faction all share, but let everyone in the End see real coordinates:
```yaml
defaultOffsetProvider: random
offsetProviderOverrides:
  - provider: disabled  # must come first, otherwise the faction providers would always apply to members.
    world: world_the_end
  - provider: constant_factionA
    permission: coordinateoffset.provider.factionA  # give this permission to Faction A
  - provider: constant_factionB
    permission: coordinateoffset.provider.factionB  # give this permission to Faction B
offsetProviders:
  disabled:
    class: ConstantOffsetProvider
    offsetX: 0
    offsetZ: 0
  constant_factionA:
    class: ConstantOffsetProvider
    offsetX: -30336
    offsetZ: 14816
    worldScaling:
      world_nether: 0.125
  constant_factionB:
    class: ConstantOffsetProvider
    offsetX: -89008
    offsetZ: -36096
    worldScaling:
      world_nether: 0.125
```


# Using World Alignment
One potential downside of obfuscating coordinates is that it can make multiworld scenarios difficult to navigate. For example, the Nether is commonly used for fast travel because one block of movement in the Nether will translate to eight blocks in the Overworld. Linking up Nether portals often involves coordinate conversions, by multiplying or dividing by 8.

**World Alignment** is an optional provider configuration for `RandomOffsetProvider` and `ZeroAtLocationOffsetProvider`. It allows you to specify a list of world pairs that use linked coordinate systems. The default on each of these providers will behave predictably with the Vanilla behavior of the Overworld and Nether:
```yaml
    worldAlignment:
      - world:world_nether:8
```
With this config, any player who enters `world_nether` while they already have an offset for `world` will receive an offset that is 1/8th of their offset in `world`. Likewise, any player who enters `world` while they already have an offset for `world_nether` will receive an offset that is 8 times larger than their offset in `world_nether`. This means that players are fully able to use any coordinate translation techniques on the coordinates that they see, as if the offset were not configured at all.

:warning: Be sure to **disable** the provider's `resetOnWorldChange` setting, or world alignment will not work at all since the offsets do not persist across worlds.

If you have multiple sets of worlds, or worlds using different names than the defaults, you can add any number of pairs to this list:
```yaml
    worldAlignment:
      - spawnworld:spawnworld_nether:8
      - premiumworld:premiumworld_nether:8
```

If you have worlds that link coordinates 1:1 (meaning that there is no scaling), you can use a scale factor of 1:
```yaml
    worldAlignment:
      - world:world_parallel:1
```

If you use Multiverse-NetherPortals scaling, you can match different scaling factors per world. Note that you need to list all possible pairs of worlds that someone might travel between:
```yaml
    worldAlignment:
      - world:world_nether:8
      - world_nether:world_supernether:8
      - world:world_supernether:64
```

:warning: Scale factors must be a power of two (1, 2, 4, 8, 16...).