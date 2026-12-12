---
title: Events
description: Use LuaHUD events and intervals to update your Minecraft HUD and respond to gameplay events.
sidebar:
  order: 35
---

All previous examples had one problem: They ran once when the profile loaded.

You need to use **Events** to make your HUDs update or respond to game events.

All events are available at [Events reference](/api/events)

## Listen for an event
`lh.on(event, callback)` runs the callback each time the event fires:
```lua
lh.on("tick", function()
    lh.drawln("Health: " .. lh.player.health)
end)
```
This code runs every tick, so our HUD finally updates 20 times a second.

`"tick"` is more than enough for most things. You could also use `"render"`, if you want your HUD to update {your fps} times a second rather than 20.

## Read Event Payload
Some events pass a value as the first argument of the callback. For example, `"item-pickup"` passes an [ItemStack](/models/item-stack/).
```lua
lh.on("item-pickup", function(stack)
    lh.drawln("Picked up " .. stack.count .. "x " .. stack.name)
end)
```
This callback runs when your player picks up an item. But the text on the screen until a new one redraws it. See [Sections](/sections/sections/) and [Drawing Lifetime](/sections/drawing-lifetime/) for more.

## Intervals
Use `lh.setInterval(count, event, callback)` to run a callback every `count` times of `event`.

Each timer counts its selected event from registration, first  runs on the requrested occurence, and then starts counting again.
```lua
lh.setInterval(20, "tick", function()
    lh.drawln("FPS: " .. lh.perf.fps)
end)
```
The first draw happens on the 20th client tick after registration and refreshes every 20 ticks (1 second).

Now continue to [Elements](/basics/elements) to see more than text.
