---
title: Working with Game Data
description: Read Minecraft game data in LuaHUD with fields and models, and handle optional values safely.
sidebar:
  order: 30
---

The [API Tree](/api) starts at `lh`.

Most game information is readable under here: `lh.perf.fps`, `lh.player.health`, `lh.pos.biome.name`, and so on.

:::note
If you copy and paste codes below, they'll only run **once**, and stay at the initial value.

Take a look at [Events](/basics/events) to understand, or simply wrap them inside `lh.on("tick", function()  your code here!!  end)`
:::

## Fields
These are the simplest ones. For example `lh.perf.fps` is a **field**.
```lua
local fps = lh.perf.fps
lh.drawln(fps)
```
`lh.perf` is the namespace and `fps` is the field. Getting information is as easy as reading it.

Fields are actually functions in the background. So don't think that they're costless. They are not calculated unless read.

## Models
An item stack or block is represented by a table-like **model** with named fields.
```lua
local stack = lh.slots.mainHand
if stack.count == 0 then return end

lh.drawln(stack.name .. " x" .. stack.count)
if stack.breakable then
    lh.drawln("Durability: " .. stack.damageLeft .. " /" .. stack.maxDamage)
end
```
Model expose their own fields just like `lh`. So `pairs(model)` doesn't necessarily enumerate the fields. You can overwrite the fields, but obviously you can't change the ingame values.

### Input Models

When you read an `ItemStack` from the game, it's guaranteed to have a name. But you don't have to know its name to draw it on the screen. That's why most models have an `Input` version of them like `ItemStackInput`.

For example: `ItemStackInput` has a required `id`, `count` is optional, and `name` is not used.
```lua
local chestplate = lh.slots.chest -- this is an itemStack
local fakeItem = {
    id = "minecraft:diamond_chestplate",
    count = 23,
}
-- Both can be drawn perfectly fine
lh.drawStack(chestplate)
lh.drawStack(fakeItem)
```

### Inheritance
There's not much examples for this, but it's worth to mention.

For example `LocalPlayer` inherits `Player`, and `Player` inherits `Entity` just like in the real game.

You can pass `lh.player` to functions that want an `Entity`, and read values from a `Player` just like an `Entity`.

```lua
local entity = lh.facing.getTargetEntity(6)
local player = entity:asPlayer()
local localPlayer = lh.player

lh.drawEntity(localPlayer, { scale = 2, newLine = true })
lh.drawln("Distance: " .. player:distanceTo(localPlayer))
```
This assumes the target entity is not nil and a player. Otherwise it'll give a nil error, see below.

### Nil Check
Models may be `nil`. For example if no music is playing nearby, `lh.sound.record` will be nil and Lua will throw an error the second you try to index it.
```lua
local record = lh.sound.record
if record ~= nil then -- Always nil check if the model can be nil
    lh.drawln(record.name .. " - " .. record.remaining .. "s left")
end
```

Continue to [Events](/basics/events) to make these HUDs update.
