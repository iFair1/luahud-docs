---
title: Values, Models, and Events
description: Expose Java values and objects to LuaHUD profiles and publish custom events.
sidebar:
  order: 20
---

Once your [addon is registered](/addons/create-an-addon/), you can expose values, describe Java objects as Lua tables, and publish events that profiles can subscribe to.

## Expose values and models

Inside the `api.root().namespace(...)` block, use `string`, `integer`, `number`, or `bool` to expose a value. LuaHUD calls the supplier when Lua reads the field.

```java
addon.string("status", "Current addon status", () -> "Ready");
```

A profile reads the value as `lh.exampleAddon.status`. To expose a structured value, reuse a type from `api.models()` when one exists, such as `api.models().itemStack()`. For your own Java type, register a model with `api.model(...)` and declare the fields scripts should see.

```java
record Score(int total) {}

var score = api.model("Score", Score.class);
score.field("total", LuaType.integer(), "Total points", Score::total);
api.root().namespace("exampleAddon", addon -> {
    addon.model("score", score, "Current score", () -> new Score(42));
});
```

Lua profiles can then read `lh.exampleAddon.score.total`.

## Publish an event

Register the event in `register` and keep the returned handle. Event names are shared across addons, so prefix the name with your mod ID. For example, add these members to `ExampleAddon`, call `registerEvents(api)` from `register`, and import `EventType` and `Events` from `dev.ifair.luahud.api`.

```java
private EventType<Integer> scoreChanged;

private void registerEvents(LuaApiRegistrar api) {
    scoreChanged = api.event("example-addon-score-changed", LuaType.integer(), "The new total score");
}

// Call this from your addon's game logic when the score changes.
public void onScoreChanged(int total) {
    Events.fireEvent(scoreChanged, total);
}
```

Publish events after startup while the profile is active, so its Lua listener can receive them. Use `api.event(name, description)` and `Events.fireEvent(handle)` for events without a payload.

```lua
lh.on("example-addon-score-changed", function(total)
    lh.draw("Score: " .. total)
end)
```

See [Events](/basics/events/) for how profiles listen for events.
