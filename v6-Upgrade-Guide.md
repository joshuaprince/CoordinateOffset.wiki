A lot changed in CoordinateOffset version 6.0.0. If you used the plugin before November 2025, you were probably on v4 or even v3*. This guide explains what all changed and how it might affect you.

_*You might have used v5, in which case most (but not all) of this guide still applies._

# Important Changes

* Minimum Minecraft version is **1.21.4**.
* **Spigot** is no longer supported. Paper and forks only. (Read [here](https://github.com/joshuaprince/CoordinateOffset/releases/tag/v5.0.0) for more info)
* **[PacketEvents](https://github.com/retrooper/packetevents/releases) is now required** as a dependent plugin.

# New Commands: Manual Offset Changes

There are now commands to change players' offsets immediately.
* `/offset regenerate <PlayerName>`: Immediately calls on an offset provider to regenerate a player's offset.
* `/offset set <x> <z> <PlayerName>`: Set a player's offset to a specific value.

Read the [Commands Guide](https://github.com/joshuaprince/CoordinateOffset/wiki/Commands-and-Permissions) for more details.

# Configuration Changes

`config.yml` had a serious overhaul in v6. Before even talking about how the available options changed, here are a few general changes:

* Prior versions of configuration are fully supported and automatically migrate to the newest version on plugin load.
* _(Starting in v5)_ **Comments and unrecognized configuration keys are wiped from `config.yml` on startup**. Configuration is now updated with new keys, reformatted, and saved when the plugin loads or reloads.
* _(Starting in v5)_ Any time the config version changes, the plugin will automatically back up your old config. It will be placed in the same plugin folder at a file named (for example) `config.v4.old.yml`.

## Global Settings

* `debug`: Option removed. It wasn't intended for production use and caused bugs.
* `obfuscateDebugPropertySubscriptions`: Option added for 1.21.9+ offset leakage.

## Add PermissionOffsetProvider

[PermissionOffsetProvider](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#permissionoffsetprovider) is a new built-in offset provider. It allows you to apply offsets to players by assigning them permission nodes, such as `coordinateoffset.offset.160.-400`.

A PermissionOffsetProvider is included in the default configuration, but it will not be added if upgrading from v5 or below. To configure offsets with permissions, add the following to your configuration:
```yaml
offsetProviders:
  permission:
    class: PermissionOffsetProvider
    prefix: coordinateoffset.offset
```

Then, apply this new offset provider (e.g. with `defaultOffsetProvider: permission`) and assign players permissions like `coordinateoffset.offset.160.-400`. Be sure to assign everyone exactly 1 permission of this format; players without a permission get a zero offset and players with more than one get an arbitrarily-selected one.

## Rename `resetOn`/`persistent` to `regenerateOn`

Offset "reset" events are now called "regenerate" throughout the plugin. These keys in RandomOffsetProvider and ZeroAtLocationOffsetProvider classes have changed names:
* `resetOnDeath` > `regenerateOnDeath`
* `resetOnWorldChange` > `regenerateOnWorldChange`
* `persistent` > `regenerateOnJoin` (inverted logic - `true` becomes `false` on upgrade to keep behavior the same)

## Add `regenerateOnTeleport`

Offsets may now regenerate when a player teleports any distance within the same world. This affects RandomOffsetProvider and ConstantOffsetProvider classes.
* `regenerateOnTeleport` is a new key in these two providers. When true, offsets will be randomized or re-centered respectively whenever a player teleports.
* `minimumTeleportDistance` is a new key in these two providers. Teleports over a distance below this number will not regenerate offsets.

This used to be a hidden configuration, `resetOnDistantTeleport`, that required an opt-in to use. It's now safe to use and does not have a minimum distance.

## World alignment and scaling settings moved

Keys `worldScaling` and `worldAlignment` are deleted from all offset provider classes. These keys helped align multiple worlds by, for example, lining up the overworld and nether so that their coordinates are 1/8th of each other like in vanilla Minecraft.

**Relative world scales are now determined automatically.**

If your world scales are custom or you use worlds beyond the standard overworld/nether/end, you may add `worldCoordinateScaleOverrides` at the root of config.yml as described in the [Configuration Guide](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#worldcoordinatescaleoverrides). These are **not** automatically migrated from previous `worldScaling` or `worldAlignment` configs. This key is not included with the default config, you have to add it yourself if you need it.

## Expand provider override syntax

The `offsetProviderOverrides` list now supports a wider range of inputs. General syntax is unchanged; all entries in the list require a `provider` key and the following optional keys.
* `player` (previously `playerUuid`): Now supports player name or UUID.
* `world`: Now supports world name (`world`), key (`minecraft:overworld`), or UUID.
* `permission`: Unchanged.

# Other Changes

## Bedrock players always bypass offsets

Coordinate offsets have never been supported for Bedrock players who join the server through Geyser. Now, the plugin automatically detects Bedrock players and ensures offsets are not applied. If protecting the true coordinates of the world is important to you, you cannot use the Geyser plugin (see [Incompatible Plugins](https://github.com/joshuaprince/CoordinateOffset/wiki/Implications-and-Limitations#incompatible-plugins) page for a workaround).

## Customizable messages

Most messages sent to players can now be customized in the new `messages.yml`, automatically generated alongside `config.yml`.