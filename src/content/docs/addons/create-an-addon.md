---
title: Create an Addon
description: Build a Fabric addon that exposes a Java function to LuaHUD profiles.
sidebar:
  order: 10
---

A LuaHUD addon is a client-side Fabric mod that extends the `lh` API. Use an addon to expose Java or other mods' data to Lua profiles. To share a HUD built with the existing Lua API, see [Hudpacks](/miscellaneous/hudpacks/).

## Set up a Fabric project

Follow Fabric's [project setup guide](https://docs.fabricmc.net/develop/getting-started/creating-a-project) and select a Minecraft version supported by the LuaHUD JAR you want to use. For Minecraft 1.21.x, use JDK 21 and a Fabric Loom project with remapping enabled.

Place the matching LuaHUD JAR in a `libs/` directory at the root of your project. Add it to the existing `dependencies` block in `build.gradle`, replacing `luahud.jar` with the actual filename. Keep Fabric API in your project's dependencies, since LuaHUD requires it.

Loom strips nested JAR entries when remapping mod dependencies for development, so add LuaHUD's Lua engine, Cobalt, to the development runtime. This example uses Cobalt 0.9.9, which ships with LuaHUD 0.5.0.

```groovy title="build.gradle"
repositories {
    maven { url = 'https://maven.squiddev.cc' }
}

dependencies {
    modImplementation files('libs/luahud.jar')
    runtimeOnly 'cc.tweaked:cobalt:0.9.9'
}
```

## Register a Lua function

Create `com/example/ExampleAddon.java` under `src/client/java` if your project splits client sources, or under `src/main/java` otherwise. The example exposes the function as `lh.exampleAddon.greet(name)`.

```java title="ExampleAddon.java"
package com.example;

import dev.ifair.luahud.api.LuaApiRegistrar;
import dev.ifair.luahud.api.LuaHudApiEntrypoint;
import dev.ifair.luahud.api.LuaType;

public final class ExampleAddon implements LuaHudApiEntrypoint {
    @Override
    public void register(LuaApiRegistrar api) {
        api.root().namespace("exampleAddon", addon -> {
            var greet = addon.function("greet", LuaType.string(), "Greet a player by name");
            var name = greet.parameter("name", LuaType.string(), "Player name");
            greet.call(args -> "Hello, " + args.get(name) + "!");
        });
    }
}
```

In `src/main/resources/fabric.mod.json`, set `environment` to `client`, add `luahud:api` to `entrypoints`, and add `luahud` to `depends`. Keep your project's existing metadata and dependency entries. This example targets LuaHUD 0.5.x.

```json title="fabric.mod.json (relevant fields)"
{
  "environment": "client",
  "entrypoints": {
    "luahud:api": ["com.example.ExampleAddon"]
  },
  "depends": {
    "luahud": "~0.5.0"
  }
}
```

LuaHUD calls `register` at client startup. The class name in `luahud:api` must match the package and class in your Java source. Pick a namespace specific to your addon to avoid collisions with other mods.

## Test and share your addon

1. Launch the development client with `./gradlew runClient` (`gradlew.bat runClient` on Windows).
2. Join a world, [create a LuaHUD profile](/basics/create-your-first-profile/), and enable it. Put this line in the profile:

   ```lua
   lh.draw(lh.exampleAddon.greet("Alex"))
   ```

3. Check that the HUD displays `Hello, Alex!`. If `lh.exampleAddon` is `nil`, check `logs/latest.log` for registration errors and verify that the addon and LuaHUD are both loaded. Restart the client after changing the Java registration.
4. Run `./gradlew build` (`gradlew.bat build` on Windows) and share the addon JAR from `build/libs/`. Users install it alongside LuaHUD and Fabric API in their instance's `mods/` folder.

LuaHUD includes registered addon functions in `config/luahud/api/lh.lua`, so Lua editors can offer completion when configured to use the generated definitions.
