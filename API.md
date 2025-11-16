CoordinateOffset offers an API so that other plugins can interact with it. With it, you can:
* **Get the current offset of a player** so your plugin can (for example) send meaningful coordinates in messages
* **Define your own offset providers** to customize exactly how offsets are applied
* **Set and regenerate offsets** immediately

**Prefer an example? Check out the [example-api-plugin](https://github.com/joshuaprince/CoordinateOffset/tree/ver/5.0/example-api-plugin) in this repository.**

# Getting Started
Add the CoordinateOffset API dependency:

```kotlin
// build.gradle.kts
repositories {
    mavenCentral() // For latest release
    maven("https://central.sonatype.com/repository/maven-snapshots/") // For snapshots
}
dependencies {
    // Do not shade the API into your plugin.
    // Pick one option depending on which version you would like to target.
    compileOnly("com.jtprince.coordinateoffset:coordinateoffset-api:v6.0.0")
    compileOnly("com.jtprince.coordinateoffset:coordinateoffset-api:v6.0.1-SNAPSHOT")
}
```

Add CoordinateOffset as a dependency to your plugin:
```yaml
# plugin.yml
depend: [ CoordinateOffset ]  # Make CoordinateOffset a required plugin
softdepend: [ CoordinateOffset ]  # Make CoordinateOffset optional
```
```yaml
# paper-plugin.yml
dependencies:
  server:
    CoordinateOffset:
      load: BEFORE
      required: true  # or false
```

# Using the API
All accesses to the API are done through a singleton `CoordinateOffsetAPI` object. Get the singleton object through `CoordinateOffset.api()`.

```java
import com.jtprince.coordinateoffset.api.CoordinateOffset;
import com.jtprince.coordinateoffset.api.CoordinateOffsetAPI;

CoordinateOffsetAPI coApi;
try {
    coApi = CoordinateOffset.api();
} catch (NoClassDefFoundError e) {
    // CoordinateOffset is not installed.
    // Handle this case if you are making CoordinateOffset an optional dependency.
}
```

## Get a player's current offset
CoordinateOffset has an adapter layer that allows multiple platforms (such as Paper) to be compatible. Adapt any `Player` objects to an `OffsetPlayer` for use with the API.

```java
org.bukkit.entity.Player player = /* ... */;
OffsetPlayer coPlayer = coApi.adaptPlayer(player);
FixedOffset offset = coApi.getOffset(coPlayer);
```

Apply the offset to a Bukkit Location to determine which coordinates the player sees:
```java
org.bukkit.Location realBlockLocation = /* ... */.getLocation();
org.bukkit.Location locationPlayerSees = offset.apply(realBlockLocation);

/* ... */.getPlayer().sendMessage("You see coordinates " + locationToString(locationPlayerSees) + ".");
/* ... */.getPlayer().sendMessage("The real coordinates of that thing are " + locationToString(realBlockLocation) + ", but you might not know that!");
```

Or reverse the offset if you're parsing a location that a player entered:
```java
org.bukkit.Location locationPlayerSees = parseMessage(/* ... */);
org.bukkit.Location realLocation = offset.unapply(locationPlayerSees);
```

## Create your own Offset Provider
To define offsets more flexibly than providers in config.yml, you can implement your own `OffsetProvider` class. A complete example is available [here](https://github.com/joshuaprince/CoordinateOffset/blob/ver/5.0/example-api-plugin/src/main/java/com/jtprince/coordinateoffset/example/ExampleOffsetProvider.java).

Register your provider in your plugin's `onEnable`. You must pass a `deserialize` function (see example below) so that CoordinateOffset knows how to parse your provider in config.yml.
```java
public void onEnable() {
    CoordinateOffset.api().registerOffsetProviderClass("MyCustomOffsetProvider", MyCustomOffsetProvider::deserialize);
}
```

Implement your provider and a `deserialize` function:
```java
import com.jtprince.coordinateoffset.provider.*;

public class MyCustomOffsetProvider extends OffsetProvider {
    public MyCustomOffsetProvider(String userDefinedProviderName) {
        super(userDefinedProviderName);
    }

    @Override
    public Offset provideOffset(OffsetProviderContext context) {
        // Put your offset generation logic here. "context" provides a player, world, location, etc.
        int x = /* ... */;
        int z = /* ... */;
        return Offset.scalable(x, z);
        return Offset.ZERO;
        return Offset.random(10000000); // Randomize each component between +/- the provided parameter
        return Offset.align(x, z); // Round components to multiples of 8 chunks for ideal multiworld conversion
    }

    public static MyCustomOffsetProvider deserialize(OffsetProviderConfig config) {
        // Implement config parsing here. Or, to keep things simple with no config, just return.
        return new MyCustomOffsetProvider(config.getUserDefinedProviderName());
    }

    @Override
    public SequencedMap<String, *> serialize() {
        // Implement the reverse of your deserialize logic here. If not parsing config, just return.
        return new LinkedHashMap<String, Object>();
    }
}
```

You might notice that there are two subclasses of Offset that you can return, `ScalableOffset` and `FixedOffset`. The difference between the two is how they handle <b>coordinate scaling</b> in worlds like the nether. In vanilla Minecraft, the nether's coordinates are 1/8th of the overworld's. To keep this rule intact, offsets in the nether should also be 1/8th of offsets in the overworld. Most Offset creation functions, including `Offset.scalable()`, return a `ScalableOffset` which automatically divides by the world's coordinate scale when a player receives the offset. If you want to precisely control offsets and ignore the world scale, return an `Offset.fixed()` instead. (Functions above, like `getOffset`, return a `FixedOffset` which represents the final resolved offset after it has been scaled to a world.)

Apply your new provider. It will not be active unless configured in the CoordinateOffset configuration.
```yaml
# plugins/CoordinateOffset/config.yml
defaultOffsetProvider: myCustomProvider
offsetProviders:
  myCustomProvider:
    class: MyCustomOffsetProvider
```

## Regenerate a player's Offset
You can force an immediate offset change that calls upon the server's configured offset providers to generate a new offset. This is the recommended way of changing a player's offset in place (as opposed to setting a specific offset with `setOffset`). The effects are similar to running [`/offset regenerate`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Commands-and-Permissions#offset-regenerate).
```java
org.bukkit.entity.Player player = /* ... */;
OffsetPlayer coPlayer = coApi.adaptPlayer(player);
OffsetChange regenerateResult = coApi.regenerateOffset(coPlayer);
if (regenerateResult.offsetChanged()) {
    player.sendMessage("Your offset is now " + regenerateResult.newOffsetData().offset());
}
```

The returned `OffsetChange` object is a container for both the player's previous offset, newly-regenerated offset, and the data associated with both (such as which offset provider selected the offset).

## Set a player's Offset directly
You can also set a player's offset to a specific value.

The effects are similar to running [`/offset set`](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Commands-and-Permissions#offset-set). One difference is that `/offset set` results in a call to `OffsetProvider#onOffsetSetByCommand`, but using `setOffset` does not make a similar call. Therefore, an offset provider cannot adopt an offset applied via `setOffset` as described in the [command documentation](https://github.com/joshuaprince/CoordinateOffset/wiki/(v6)-Commands-and-Permissions#offset-set).

:warning: This method is not recommended for a simple reason: as soon as the player's offset _can_ change (when they teleport any distance, change worlds, or rejoin the server), the server's configured offset providers will take over again and undo the offset you applied.

This method is still available for maximum flexibility. However, to keep an offset applied for a controllable duration, you should instead create an Offset Provider and call `regenerateOffset` as described above.

```java
org.bukkit.entity.Player player = /* ... */;
OffsetPlayer coPlayer = coApi.adaptPlayer(player);
OffsetChange setResult = coApi.setOffset(coPlayer, Offset.scalable(1600, -32));
if (setResult.offsetChanged()) {
    player.sendMessage("Your offset is now " + setResult.newOffsetData().offset());
}
```