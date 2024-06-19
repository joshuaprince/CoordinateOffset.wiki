CoordinateOffset offers an API so that other plugins can interact with it. With it, you can **get the current offset of a player** (so your plugin sends meaningful coordinates in messages, for example) and **define your own offset providers** (to customize exactly how offsets are applied).

# **v4/1.21 Update**

To get the plugin working for 1.21, I had to use a fork of packetevents that I used on Maven local. ([See here](https://github.com/joshuaprince/CoordinateOffset/commit/1086e45c16be7d9a1c07b752025855b1b12971f0))

Also, I don't really know how to do publishing correctly. While I figure these things out, I recommend you do the following to use the API instead:

1. Download the latest [release](https://github.com/joshuaprince/CoordinateOffset/releases) of CoordinateOffset
2. Point your gradle.build(.kts) to the plugin directly instead of going through an artifact ID like you're supposed to:
```
implementation(files("path/to/CoordinateOffset-v4.0.0.jar"))
-- OR --
shadow(files("path/to/CoordinateOffset-v4.0.0.jar"))
-- OR --
implementation files('path/to/CoordinateOffset-v4.0.0.jar')
-- OR --
shadow files('path/to/CoordinateOffset-v4.0.0.jar')
```

I'm working on getting a Maven Central publication working, but not finding it to be the most intuitive thing to set up. Maybe some kind person who knows what I have to do with the repo to get it working can add @jtchips on Discord and help out?

**The rest of the page (beyond Getting Started) should all still be accurate.**

---


# Getting Started
Add the CoordinateOffset dependency to your `build.gradle`:

```groovy
repositories {
    ...
    maven { url "https://jitpack.io" }
}
```

```groovy
dependencies {
    implementation "com.jtprince:CoordinateOffset:v4.0.0" // Replace with the latest release version
}
```

Add CoordinateOffset as a dependency in your `plugin.yml`:
```yaml
depend: [ CoordinateOffset ]
```
You can also register CoordinateOffset as an optional dependency using `softdepend`, but this guide will not cover how to handle the case where CoordinateOffset is not installed.

# Using the API
## Get the CoordinateOffset plugin singleton
```java
import com.jtprince.coordinateoffset.*;

CoordinateOffset coordinateOffset = CoordinateOffset.getInstance();
```

## Get a player's current offset
```java
Offset offset = coordinateOffset.getOffset(event.getPlayer());
```

### Apply the offset to a Location
```java
Location realBlockLocation = block.getLocation();
Location blockLocationInPlayerSpace = offset.apply(realBlockLocation);

event.getPlayer().sendMessage("You clicked a block at " + locationToString(blockLocationInPlayerSpace) + ".");
event.getPlayer().sendMessage("(The block is really at " + locationToString(realBlockLocation) + ", but you shouldn't know that!)");
```

## Create your own Offset Provider
To define offsets more flexibly than providers in config.yml, you can implement your own `OffsetProvider` class. A complete example is available [here](https://github.com/joshuaprince/CoordinateOffset/blob/master/api-example/src/main/java/com/jtprince/coordinateoffset/apiexample/MyCustomOffsetProvider.java).

### Register your provider in your plugin's `onEnable`
```java
public void onEnable() {
    CoordinateOffset coordinateOffset = CoordinateOffset.getInstance();
    coordinateOffset.registerCustomProviderClass("MyCustomOffsetProvider", new MyCustomOffsetProvider.Factory());
}
```

### Implement your provider and a Factory for it
```java
public class MyCustomOffsetProvider extends OffsetProvider {
    public MyCustomOffsetProvider(String name) {
        super(name);
    }

    @Override
    public @NotNull Offset getOffset(@NotNull OffsetProviderContext context) {
        // Put your offset generation logic here. "context" provides a player, world, location, etc.
        return new Offset(x, z);
    }

    public static class Factory implements OffsetProvider.ConfigurationFactory<MyCustomOffsetProvider> {
        public @NotNull MyCustomOffsetProvider createProvider(
                String name, CoordinateOffset plugin, ConfigurationSection providerConfig) throws IllegalArgumentException {
            // Implement processing logic that instantiates your custom provider class here.
            // "providerConfig" will contain the user's config.yml file section for this provider.
            // If you don't want to offer any configuration, you can just pass-through like this:
            return new MyCustomOffsetProvider(name);
        }
    }
}
```

### Apply your new provider
```yaml
# plugins/CoordinateOffset/config.yml
defaultOffsetProvider: myCustomProvider
offsetProviders:
  myCustomProvider:
    class: MyCustomOffsetProvider
```

## Full example
A complete example plugin is at [`api-example`](https://github.com/joshuaprince/CoordinateOffset/tree/master/api-example).