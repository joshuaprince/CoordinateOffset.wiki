This page describes the commands and permissions provided by CoordinateOffset.

| Command | Permission* | Summary |
| ------- | ---------- | ------- |
| [`/offset`<br>`/offset query`](#offset-query) | `coordinateoffset.query` | Print a player's own offset and real coordinates. |
| [`/offset query PlayerName`](#offset-query) | `coordinateoffset.query.others` | Print someone else's offset and real coordinates. |
| | [`coordinateoffset.query.verbose`](#offset-query) | See which offset provider generated an offset while running `/offset query`. (Debug tool) |
| [`/offset regenerate`](#offset-regenerate) | `coordinateoffset.regenerate` | Immediately regenerate a player's own offset. |
| [`/offset regenerate PlayerName`](#offset-regenerate) | `coordinateoffset.regenerate.others` | Immediately regenerate someone else's offset. |
| [`/offset set <x> <z>`](#offset-set) | `coordinateoffset.set` | Set a player's own offset to a specific value. |
| [`/offset set <x> <z> PlayerName`](#offset-set) | `coordinateoffset.set.others` | Set someone else's offset to a specific value. |
| | [`coordinateoffset.bypass`](#coordinateoffsetbypass) | Bypass all offsets and see the real coordinates of the world. |
| [`/offset reload`](#offset-reload) | `coordinateoffset.reload` | Reload CoordinateOffset plugin configuration from `config.yml`. |

 \* All permissions default to operators only.

## `/offset query`

The query command shows the command sender their own (or someone else's) coordinate offset and real location.

```yaml
/offset  # show your own offset
/offset query  # same as /offset
/offset query Player1  # show Player1's offset
```

If real coordinates are not intended to be secret, `coordinateoffset.query` could be useful to grant to players.

Players with the permission `coordinateoffset.query.verbose` see one extra line when they run any of the query commands. The extra line shows which [offset provider](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#applying-offset-providers) generated the offset. This is useful for debugging and making sure players are getting the offsets they should be getting.

## `/offset regenerate`

The regenerate command forcibly runs an offset provider on a player again to change their offset immediately.

```yaml
/offset regenerate  # regenerate your own offset
/offset regenerate Player1  # regenerate Player1's offset
/offset regenerate @a  # regenerate everyone's offset
```

The effects of `/offset regenerate` vary depending on which offset providers are configured and applied. 
* A `ConstantOffsetProvider` won't do anything when regenerated.
* A `PermissionOffsetProvider` will re-check the player's permissions and apply the correct offset based these permissions.
* A `RandomOffsetProvider` re-rolls the player's offset. The new offset is saved in the player's persistent data and their previous random offset is lost.
* A `ZeroAtLocationOffsetProvider` sets the player's offset equal to their current real coordinates. The new offset is saved in the player's persistent data and their previous offset is lost.

Note that `/offset regenerate` **overrides any configured [`regenerateOn`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#randomoffsetprovider) rules for the provider**. Even if all `regenerateOn*` options are set to false, this command will still work, and the previous offset will be lost.

## `/offset set`

The set command immediately sets a player's offset to a specified value.

```yaml
/offset set 1600 -320  # set your own offset
/offset set -100000 0 Player1  # set Player1's offset
/offset set 0 0 @a  # clear everyone's offset (show real coordinates)
```

The next time the player joins the server, respawns, changes worlds, or teleports, **standard offset provider rules take effect again**. However, some offset providers may adopt the offset you specified. These are the rules:
* `/offset set` only affects whichever offset provider generated the player's **_previous_** offset.
* If the player's previous offset was from a `ConstantOffsetProvider` or `PermissionOffsetProvider`, the specified offset is **_ephemeral_**. As soon as the player joins, respawns, changes world, or teleports any distance, the specified offset will be lost and the provider's offset will be restored.
* If the player's previous offset was from a `RandomOffsetProvider` or `ZeroAtLocationOffsetProvider`, the specified offset is _**persistent**_. It will be "adopted" by the relevant provider. The specified offset will remain active on the player until an enabled `regenerateOn` rule takes effect.
  * If all `regenerateOn*` options are set to false, then the offset specified will stick with the player permanently.
  * If (for example) `regenerateOnDeath` is true, then the offset specified will be lost when the player dies and respawns.
  * **All offsets are only persistent within a single offset provider.** This means that if an [`offsetProviderOverride`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#offsetprovideroverrides) rule is set in the nether, and you apply an offset with `/offset set` in the overworld, that specified offset will not carry over to the nether.

## `coordinateoffset.bypass`

Players with the `coordinateoffset.bypass` permission always receive an offset of zero and therefore see real coordinates.

It is highly recommended that all administrators, moderators, and staff in general be given this permission. Coordinate offsets make their jobs harder when it comes to things like detecting cheaters and rolling back griefing.

This functionality can be disabled for testing purposes by setting [`bypassByPermission`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide#bypassbypermission) to false. Be careful to leave this option on true for a live server so that coordinates are not obfuscated for staff members.

## `/offset reload`

The reload command refreshes [`config.yml`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Configuration-Guide) and `messages.yml`. If either file is incorrectly formatted, the previous configuration will remain in effect and an error message will be displayed.