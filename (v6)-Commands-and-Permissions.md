This page describes the commands and permissions provided by CoordinateOffset.

| Command | Permission* | Summary |
| ------- | ---------- | ------- |
| `/offset`<br>`/offset query` | `coordinateoffset.query` | Print a player's own offset and real coordinates. |
| `/offset query PlayerName` | `coordinateoffset.query.others` | Print someone else's offset and real coordinates. |
| | `coordinateoffset.query.verbose` | See which offset provider generated an offset while running `/offset query`. |
| `/offset regenerate` | `coordinateoffset.regenerate` | Immediately regenerate a player's own offset. |
| `/offset regenerate PlayerName` | `coordinateoffset.regenerate.others` | Immediately regenerate someone else's offset. |
| `/offset set <x> <z>` | `coordinateoffset.set` | Set a player's own offset to a specific value. |
| `/offset set <x> <z> PlayerName` | `coordinateoffset.set.others` | Set someone else's offset to a specific value. |
| | `coordinateoffset.bypass` | Bypass all offsets and see the real coordinates of the world. |
| `/offset reload` | `coordinateoffset.reload` | Reload CoordinateOffset plugin configuration from `config.yml`. |

 \* All permissions default to operators only.

## `/offset query`

The query command shows the command sender their own (or someone else's) coordinate offset and real location.

```yaml
/offset  # show your own offset
/offset query  # same as /offset
/offset query Player1  # show Player1's offset
```

If offsets are not intended to be secret, `coordinateoffset.query` could be useful to give to players so that they can see their real coordinates.

Players with the permission `coordinateoffset.query.verbose` see one extra line when they run any of the query commands. The extra line shows which offset provider generated the offset. This is useful for debugging and making sure players are getting the offsets they should be getting.

## `/offset regenerate`

The regenerate command forcibly runs an offset provider on a player again to change their offset immediately.

```yaml
/offset regenerate  # regenerate your own offset
/offset regenerate Player1  # regenerate Player1's offset
/offset regenerate @a  # regenerate everyone's offset
```

The effects of `/offset regenerate` vary depending on which offset providers are configured and applied. 
* A RandomOffsetProvider will always re-roll the player's offset. The new offset is saved in the player's data, so their previous random offset is lost.
* A ZeroAtLocationOffsetProvider will always set the player's offset equal to their current real coordinates. The new offset is saved in the player's data, so their previous offset is lost.
* A ConstantOffsetProvider won't do anything when regenerated. What more do you want from it? That's its job.

Note that `/offset regenerate` **overrides any configured `regenerateOn` rules for the provider**. Even if all `regenerateOn*` options are set to false, this command will still work, and the previous offset will be lost.

## `/offset set`

The set command immediately sets a player's offset to a specified value.

```yaml
/offset set 1600 -320  # set your own offset
/offset set -100000 0 Player1  # set Player1's offset
/offset set 0 0 @a  # clear everyone's offset (show real coordinates)
```

The next time the player joins the server, respawns, changes worlds, or teleports, **standard offset provider rules take effect again**. However, some offset providers may adopt the offset you specified. These are the rules:
* `/offset set` only affects whichever offset provider generated the player's **_previous_** offset.
* If the player's previous offset was from a `ConstantOffsetProvider`, the specified offset is **_ephemeral_**. Any join, respawn, world change, or teleport will cause the specified offset to return to the one configured in the constant provider.
* If the player's previous offset was from a `RandomOffsetProvider` or `ZeroAtLocationOffsetProvider`, the specified offset is _**persistent**_ as it is adopted by the relevant provider. The specified offset will remain active on the player until an enabled `regenerateOn` rule takes effect.
  * If all `regenerateOn*` options are set to false, then the offset specified will stick with the player permanently.
  * If (for example) `regenerateOnDeath` is true, then the offset specified will be lost when the player dies and respawns.
* **All offsets are only persistent within a single offset provider.** This means that if an `offsetProviderOverride` rule is set in the nether, and you apply an offset with `/offset set` in the overworld, that specified offset will not carry over to the nether.

## `coordinateoffset.bypass`

Players with the `coordinateoffset.bypass` permission always receive an offset of zero from offset providers.

It is highly recommended that all administrators, moderators, and staff in general be given this permission. Coordinate offsets make their jobs harder when it comes to things like detecting cheaters and rolling back griefing.

This functionality can be disabled for testing purposes by setting the `bypassByPermission` configuration option to false. Be careful to leave this option on true for a live server so that staff does not have their coordinates obfuscated.

## `/offset reload`

The reload command refreshes `config.yml`. If the file is incorrectly formatted, the previous configuration will remain in effect and an error message will be displayed.