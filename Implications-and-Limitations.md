**:warning: Spoofing coordinates WILL break things :warning:**. You need to be aware of these implications and accept them before enabling the plugin on your server. Some of these implications are **unfixable**.

# Incompatible Plugins
The following plugins are known to be incompatible with CoordinateOffset:
* **Anticheats** (Grim, Vulcan): Offsets are a hack that exists between the server and client. Anticheats detect hacks. You will probably get a lot of **false positives**. Legitimate players may face glitchy movement or be frozen entirely.
    * Recommendation: Turn off anticheat settings that cancel movement, and opt for reporting-only modes instead. Expect false reports and learn how to spot them.
    * Users have recommended **Themis** with a high "hack threshold" or in reporting-only mode.
    * **ALWAYS test with an offset applied on yourself before deploying to production.**
* **Geyser** (Plugin): Offsets generally work with Bedrock players, but when Geyser is installed as a plugin on your server, it will hook into the server code to fix block collisions. This collision-fixing code does not work well with CoordinateOffset, so Bedrock players' movement will be very buggy.
    * Offsets are automatically disabled for players using a Bedrock client. (v6.0.0+ only)
    * Workaround: Instead of installing Geyser as a plugin, run the "standalone" Geyser process or install Geyser on Velocity. From limited testing, these Geyser instances do not have the collision issue mentioned above, but support is firmly "use at your own risk".

### Partially-Compatible Plugins
CoordinateOffset has special handling for the following plugins. Read carefully if you use any of them.
* **Distant Horizons Support (_The Plugin, not the client mod!_)**: When the server sends level-of-detail (LOD) data via this plugin, CoordinateOffset v6.1.0+ adjusts the data as needed for proper functionality with the following caveats. _(If a player uses the mod, but the server plugin is not installed, then only the last bullet point applies.)_
    * Offset X and Z components must be a **multiple of 64** for the server to send LOD data.
        * If a player has an offset that is not evenly divisible by 64, server-sent LOD data will be blocked and a warning will appear in the console.
        * The `offsetsAreMultiplesOfBlocks` configuration setting can help ensure offsets are multiples of 64. If set to `auto`, CoordinateOffset will detect when Distant Horizons Support is installed on the server and ensure _newly-generated_ offsets are compatible.
    * If a player's offset ever changes (via a `regenerateOn*` event, command, etc.), all LOD data the player has cached will become misplaced. The player must manually delete their cache located at `.minecraft/Distant_Horizons_server_data/<server name>` to fix misplaced LODs.

If you find another plugin to be incompatible with CoordinateOffset, please open a [bug report](https://github.com/joshuaprince/CoordinateOffset/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=)!

# Commands
Commands with coordinates, like `/tp 100 64 100`, process those coordinates in real coordinate space, **not** in the sender's offsetted coordinates. This means:
* If a player uses the Tab key to auto-complete the coordinates of the block they think they are looking at, the server will process a completely different block.
* If a player tries to teleport to a specific coordinate, they might not end up where they expect.
    * This includes teleport commands executed by client-side mods, such as minimap and waypoint teleport.

It is **highly recommended** that you disable offsets for any players that have access to "administrative" commands, such as rollback and direct coordinate teleportation. Give the permission `coordinateoffset.bypass` and make sure that `bypassByPermission` is enabled in the CoordinateOffset config.

# Player Mods
Some client-side mods rely on coordinates being consistent. Be aware of the mods your players might be using that this plugin might break.
* **Minimap/Waypoint mods (JourneyMap, Xaero's Minimap)**: If a player's offset changes, any waypoints they have saved will show up in the wrong place.
* **World map mods (JourneyMap, Xaero's World Map)**: If a player's offset changes, the parts of the world they have mapped with a mod will show up in the wrong place.
* **Chunk caching mods (Bobby, Farsight, Distant Horizons)**: If a player's offset changes, any chunks they have explored will either not show up, or will show up in the wrong place.
    * **Workaround for Map and Chunk Caching mods**: Avoid regenerating offsets.

# World Border
Players receive world border packets as soon as they join the server. If those packets were offsetted like all the others, it would be easy to intercept those packets, do some math, and have a coordinate system relative to the border that is both consistent and shareable.

Instead, the plugin offers an `obfuscateWorldBorder` option that is enabled by default. This is what it does:
* If a player cannot see the world border, border packets are adjusted so that it is completely hidden.
* If a player can see the border, border packets are adjusted so that the "walls" they can see are visible, but the walls they cannot see are impossible to determine.

When `obfuscateWorldBorder` is disabled, the border is offsetted just like other packets.

### Implications of `obfuscateWorldBorder = true` (default behavior):
* The world border cannot properly animate movement over time. Players might need to quit and rejoin to accurately see a border that is changing size or center. (The border still correctly enforces damage when players are outside the border, and prevents breaking blocks outside the border.)
* Any players that can see a border wall when the border changes size will not see the border change until they rejoin or move away from the border.
* **Use this mode if your server does not require frequent border changes.**

### Implications of `obfuscateWorldBorder = false`:
* Players might intercept packets and use them to generate a consistent and shareable coordinate system.
* **Use this mode if your server (a) uses moving world borders, AND (b) you are okay with a potential coordinate leak to a crafty player.**