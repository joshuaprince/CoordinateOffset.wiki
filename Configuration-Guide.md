This guide describes how to configure CoordinateOffset to apply "offsets" to each player.

**Want examples instead? Try [Configuration Examples](https://github.com/joshuaprince/CoordinateOffset/wiki/Configuration-Examples).**

# TL;DR

* The default plugin config applies a **random offset to players' coordinates** the first time they join the server.
* In the default plugin config, **offsets never change** for any player. The plugin saves each player's random offset and does not regenerate it. Use `regenerateOn` rules in the plugin configuration to make them change on certain occasions or [`/offset`](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions#offset-regenerate) commands to change them immediately.
* **Server operators bypass offsets** by default. Control this more finely by granting or revoking the permission `coordinateoffset.bypass`.

# The Basics

## Offsets

An **"offset"** is the difference between a player's real coordinates and the coordinates the player sees. Offsets are vectors with `X` and `Z` components. Mathematically expressed:

```math
\begin{pmatrix}
x \\
z
\end{pmatrix}_{O}
=
\begin{pmatrix}
x \\
z
\end{pmatrix}_{R}
-
\begin{pmatrix}
x \\
z
\end{pmatrix}_{F3}
```

`O` is a player's offset, `R` is the player's real coordinates, and `F3` is the coordinates the player sees if they open the F3 menu. This equation can of course be rearranged to show how to reconstruct real coordinates if both an offset and F3 coordinates are known. `Y` coordinates are unaffected by offsets.

Offset vectors look like `[x=..., z=...]` in the plugin. For example, a player named _Player1_ could have offset `[x=1600, z=-128]`. When _Player1_ joins the server, this is what they see:

* _Player1_ spawns at the Overworld spawn point, which is located at `(100, 100)`.
* _Player1_ presses F3. They see that they are at `(-1500, 228)`.
* _Admin2_, who is an operator on the server, has no offset. _Admin2_ teleports to _Player1_. When _Admin2_ presses F3, they see the "real" coordinates of the world: `(100, 100)`.
* _Player1_ and _Admin2_ both see the same world, and see each other. The only difference is the numbers they see in the F3 menu.

There are many ways to apply and use offsets to achieve a goal for your server. Some goals rely on the exact offset remaining **secret**, either from the player or from all players.

## Offset Providers

An **"offset provider"** is a set of rules that tells CoordinateOffset how to generate offsets for players. Each provider includes a "class", which describes the general behavior of the offset provider, and various parameters for that class. Here are the available offset provider classes included with the plugin:

* **ConstantOffsetProvider**: Always generates the same specific offset that is set in the configuration.
* **PermissionOffsetProvider**: Checks for a formatted permission, such as `coordinateoffset.offset.-160.128`, to generate an offset.
* **RandomOffsetProvider**: Generates a random offset, different for every player. This may be re-rolled on various occasions if the provider is configured to do so.
* **ZeroAtLocationOffsetProvider**: Generates an offset centered on the player's location when the offset generates. This may be regenerated on various occasions if the provider is configured to do so.

**You may define as many offset providers as you want** and apply them based on the player's identity, world, and permissions.

Offset providers are configured in `plugins/CoordinateOffset/config.yml`. A provider does not have any effect until it is applied on a player.

# Global Settings
### `bypassByPermission`
_Default: `true`_

If true, players with the `coordinateoffset.bypass` permission will bypass all providers and see their real coordinates. If false, all players are subject to configured offset providers.<br><br>It may be useful to disable this while testing the plugin, since server operators have this permission by default. However, for a live server, you should really enable this and give the permission to admins so they can see where they are and use commands that take coordinates.

### `fixCollision`
_Default: `true` for both `bamboo` and `dripstone` subkeys_

If true, the respective block (bamboo and dripstone/sulfur spike) will be patched to have no server-side collision. This fixes a movement glitch near these blocks described in [#8](https://github.com/joshuaprince/CoordinateOffset/issues/8). If false, the block will not be patched. It is strongly recommended to leave this enabled unless it causes problems, because disabling it makes moving through bamboo, dripstone, and sulfur spikes extremely glitchy while an offset is applied.

### `obfuscateWorldBorder`
_Default: `true`_

If true, world border packets will be modified so that only nearby "border walls" can be determined. See [here](https://github.com/joshuaprince/CoordinateOffset/wiki/Implications-and-Limitations#world-border) for more details. :warning: **Turning this off may leak coordinates.**

### `obfuscateDebugPropertySubscriptions`
_Default: `true`_

If true, [Minecraft debug properties](https://minecraft.wiki/w/Debug_property) that request extra server-side information will be blocked for all players who have an offset. Some properties like `MC_DEBUG_BRAIN` show data which includes real coordinates. The coordinates in these debug displays are not offsetted. :warning: **Turning this off may leak coordinates.**

### `offsetsAreMultiplesOfBlocks`
_Default: `auto`_

The X and Z components of offsets are rounded to the nearest multiple of this number of blocks before being applied. For example, setting this to 64 ensures that offsets will be generated with values in the sequence `±0, 64, 128, 192...`. This value must be at least 16 and a power of 2 (such as 16, 32, 64, 128...). If set to `auto`, the following rules apply for deriving its value:
* If [Distant Horizons Support](https://modrinth.com/plugin/distant-horizons-support) is installed on the server, then the value will be 64. (DHS sends 64-block sections, therefore offsets must be divisible by 64 for DHS to work; see [Implications and Limitations](https://github.com/joshuaprince/CoordinateOffset/wiki/Implications-and-Limitations) for more details)
* Otherwise, the value will be 16.

### `verbose`
_Default: `false`_

Enables extra logging in the server console whenever the plugin generates an offset for a player. Use this to confirm which provider is being selected for a player, or to debug overrides.

### `worldCoordinateScaleOverrides`
_Default: Not included in `config.yml`_

A mapping of custom coordinate scales to apply to worlds. This option is not part of the default configuration; default scaling for the overworld and end dimensions is 1.0, nether is 8.0. Offsets are always divided by the scale provided here to ensure that portal travel lines up as expected. World names (`world`), keys (`minecraft:overworld`), and UUIDs are all valid keys in this section. Example:

```yaml
worldCoordinateScaleOverrides:
    world_nether: 1.0
    "minecraft:overworld": 2.0
```

# Offset Provider Classes

## ConstantOffsetProvider
The Constant Offset Provider class defines a static offset that all players share. Remember that these numbers will **subtracted** from players' real coordinates.
| Key | Type | Required | Description |
| --- | ---- | -------- | ----------- |
| `offsetX` | integer | yes | The X-component of the offset this provider will apply when the world scale is `1.0`. |
| `offsetZ` | integer | yes | The Z-component of the offset this provider will apply when the world scale is `1.0`. |

Constant offsets scale to match the world's coordinate scale. For example, constant offsets applied in the nether will be divided by 8.0. To adjust this behavior, see [`worldCoordinateScaleOverrides`](#worldcoordinatescaleoverrides).

Both offset components will be rounded to the nearest `offsetsAreMultiplesOfBlocks`.

## PermissionOffsetProvider
The Permission Offset Provider class checks a player's permissions for a structured permission node, such as `coordinateoffset.offset.-160.128`, and applies an offset equal to the numbers found in that permission node.
| Key | Default | Description |
| --- | ------- | ----------- |
| `prefix` | `coordinateoffset.offset` | The leading string in a permission node to check. Give a player the permission node starting with this prefix and ending with `.<x>.<z>` to set that player's offset. |

Permissions should be managed by an external plugin such as [LuckPerms](https://luckperms.net/). :warning: **Do not assign [context](#permission-context) to any offset permissions\***.

Offsets specified in a permission node scale to match the world's coordinate scale. For example, offsets applied in the nether will be divided by 8.0. To adjust this behavior, see [`worldCoordinateScaleOverrides`](#worldcoordinatescaleoverrides).

Both offset components will be rounded to the nearest `offsetsAreMultiplesOfBlocks`.

If a player has no permission node matching the expected format, then the player will receive an offset of zero and a warning message will be printed in the console.

If a player has *multiple* permission nodes with the configured prefix, such as `coordinateoffset.offset.-160.128` AND `coordinateoffset.offset.0.160`, one offset will be *arbitrarily* selected between them. A warning message will be printed in this situation. To properly control of offsets, always ensure every player has *exactly 1 permission node* with the selected prefix.

## RandomOffsetProvider
The Random Offset Provider class generates a random offset for each player. This random offset can be kept constant for the same player, or re-rolled frequently to prevent coordinates from being useful.
| Key | Default | Description |
| --- | ------- | ----------- |
| `randomBound` | 100000 | The maximum possible X or Z value of a randomly-generated offset. Offsets will be within the range `(-randomBound, randomBound)`. May not exceed 30 million in positive or negative directions. |
| `regenerateOnJoin` | false | If true, each player's random offset will be re-rolled whenever they join the server. |
| `regenerateOnDeath` | false | If true, each player's random offset will be re-rolled whenever they respawn after dying. |
| `regenerateOnWorldChange` | false | If true, each player's random offset will be re-rolled whenever they enter a different world for any reason (e.g. using a portal, teleporting). |
| `regenerateOnTeleport` | false | If true, each player's random offset will be re-rolled whenever they teleport within the same world over a distance greater than `minimumTeleportDistance`. |
| `minimumTeleportDistance` | 256.0 | Defines the minimum distance in blocks that a player must teleport to have their offset regenerated.<br>:warning: You shouldn't set this below 100 — the effects of ender pearls and chorus fruit count as teleports, and it's jarring to have an offset change when someone uses these items. |

When a player's current offset was generated by a Random Offset Provider, the commands [`/offset regenerate`](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions#offset-regenerate) and [`/offset set`](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions#offset-set) persistently change the player's saved offset within that provider. `/offset regenerate` re-rolls the player's offset, and the player will keep that offset until the next enabled `regenerateOn*` event occurs. Likewise, `/offset set` applies a specific offset, which persists until a `regenerateOn*` event.

## ZeroAtLocationOffsetProvider
The Zero at Location Offset Provider class generates an offset equal to the player's coordinates at the moment the offset is generated. This means that a player will see themselves somewhere near coordinates (0, 0) whenever the offset is regenerated, regardless of their real coordinates.
| Key | Default | Description |
| --- | ------- | ----------- |
| `regenerateOnJoin` | false | If true, each player's offset will be centered on their starting location whenever they join the server. |
| `regenerateOnDeath` | false | If true, each player's offset will be centered on their spawn point (which may be the world spawn or a bed/respawn anchor) whenever they respawn after dying. |
| `regenerateOnWorldChange` | false | If true, each player's offset will be centered where they enter whenever they enter a different world for any reason (e.g. using a portal, teleporting). |
| `regenerateOnTeleport` | false | If true, each player's offset will be centered on their destination whenever they teleport within the same world over a distance greater than `minimumTeleportDistance`. |
| `minimumTeleportDistance` | 256.0 | Defines the minimum distance in blocks that a player must teleport to have their offset regenerated.<br>:warning: You shouldn't set this below 100 — the effects of ender pearls and chorus fruit count as teleports, and it's jarring to have an offset change when someone uses these items. |

When a player's current offset was generated by a Zero at Location Offset Provider, the commands [`/offset regenerate`](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions#offset-regenerate) and [`/offset set`](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions#offset-set) persistently change the player's saved offset within that provider. `/offset regenerate` centers the player's offset at their current location, and the player will keep that offset until the next enabled `regenerateOn*` event occurs. Likewise, `/offset set` applies a specific offset, which persists until a `regenerateOn*` event.

# Applying Offset Providers
Offset providers have no effect until you apply them. There are a few ways to do this:

### `defaultOffsetProvider`
Unless otherwise overridden, CoordinateOffset will use the offset provider specified in `defaultOffsetProvider`.

### `offsetProviderOverrides`
You can define a list of **override rules** in the configuration key `offsetProviderOverrides`. Override rules look like this:

```yaml
offsetProviderOverrides:
  - provider: constant
    permission: coordinateoffset.provider.my_custom_permission
    world: world
  - provider: zeroAtLocation
    world: world_nether
    player: PlayerName
```

Override rules are checked in the order they are listed in the config. The first override for which **all** optional keys match will be selected. If no override rule matches, the default offset provider will be selected.

| Rule Name | Example Values | Effect |
| --------- | -------------- | ------ |
| `provider` | `random`<br>`constant` | **(Required)** Name of the provider configured in `offsetProviders`. Any offset generation that matches this rule will use this provider. |
| `world` | `world_nether`<br>`minecraft:the_end`<br>`8f431f7b-e055-41ce-a584-d2519db85f84` | Filter this rule to a specific world by name, key, or UUID. |
| `player` | `PlayerName`<br>`b112bdf5-b4d3-4ec4-8368-5f8b07586c5d` | Filter this rule to only apply to a specific player. UUIDs are strongly recommended since players may change their names at any time. You can determine a player's UUID [here](https://mcuuid.net/). |
| `permission` | `my.permission` | Filter this rule to only apply players that have a specific permission node. :warning: Do not use a permission node that is assigned to players with [context](#permission-context)*. |

## Permission Context

<details><summary>*Why can't I set context in permissions?</summary><br>

> [Context](https://luckperms.net/wiki/Context) lets players have different permissions at different times. For example, a player could have a permission node set to true in the nether and false in the overworld.
>
> CoordinateOffset calculates an new offset **before** a player changes worlds. If you give a player a permission node in only one world, and you use that permission node as an offset provider override rule, the rule will be checked in the world the player is coming _from_, but the offset will apply in the world the player is going _to_.
>
> If you understand this caveat, you may use context in your permissions. However, you're probably better off using one of the following:
> * An offset provider override rule with a `world` filter, since that will always match the world the player is going _to_.
> * Multiple separate PermissionOffsetProviders, one per world, with unique prefixes so you can give out permissions like `coordinateoffset.offset.overworld.160.-240`, `coordinateoffset.offset.nether.0.512`

</details>