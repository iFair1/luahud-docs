---
title: Drawing Lifetime
description: Control how long LuaHUD drawings stay visible with callback updates, section durations, and IDs.
sidebar:
  order: 40
---

LuaHUD draws the HUD by [Sections](/sections/sections). At some point, they need to be *cleared*, so the hud updates, or the HUD just disappears.

## Ordinary output belongs to its callback

Without `duration`, LuaHUD doesn't clear the old section **until the same callback runs again**. Even if the callback doesn't draw anything or register a section.
```lua
lh.on("death", function(death)
    -- death.attacker is an Entity model
    if death.attacker ~= nil and death.attacker.id ~= "minecraft:player" then
        lh.section({
            anchor = "topcenter",
            offsety = 30,
        })
        lh.drawln("You died to a mob")
    end
end)
```
But you may not want this output to stay until you die once again.

## Duration
To make it disappear after some time, you can use `duration`.

```lua
lh.on("death", function(death)
    if death.attacker ~= nil and death.attacker.id ~= "minecraft:player" then
        lh.section({
            anchor = "topcenter",
            offsety = 30,
            duration = 60, -- 60 seconds in real time
        })
        lh.drawln("You died to a mob")
    end
end)
```

Now, it goes away after 60 **seconds** instead of staying forever (or being replaced after the next death).

## Section IDs
`id` prevents the same sections being drawn onto each other.

For example:

```lua
lh.on("reload", function(profiles)
    lh.section({
        id = "reload-notice",
        duration = 3,
        anchor = "topCenter",
        offsetY = 20,
    })
    lh.drawln(#profiles .. " profiles reloaded!")
end)
```

Normally if reloads happened multiple times in 3 seconds, sections would overlap. You probably don't want this to happen.

But with the an **id**, new section replaces the old one with the same id, so they never overlap.
