---
title: Elements
description: Draw text, item icons, inventory stacks, textures, 3D blocks, and entities in your LuaHUD.
sidebar:
  order: 40
---

Text is pretty useful, but also boring.

Everything that you can draw is an **Element**.

Every element's draw function get one parameter + options.

For example `lh.drawStack(stack, options)` gets [StackOptions](/options/stack-options). Options lets you define *how* you want to draw the element. See [Theming](/sections/theming) for inheritance details.

## Text
This is simply text. I don't think that this needs an explanation.

It has 2 different functions unlike the others.

- `lh.draw(text, options)`
- `lh.drawln(text, options)`

`lh.drawln` is there for convenience: 

`text` is a string, `options` is [TextOptions](/options/text-options).

Texts work with the `§` character, so you actually don't need to separate every single element for color changes. But you do need to separate them for actual hex colors.

### Example
```lua
lh.drawln("I am a text!", {
    backgroundColor = "#AA000000",
    shadow = false,
})
lh.draw("I am another text in a new line! ")
lh.drawln("Hello, we're at the same row")
```

## Item

This name is quite confusing. It actually includes **Blocks** too. But it has a difference from the 3D block rendering below. This draws the **item** version of the block.

Yes, in Minecraft every block (excluding fluids, air, fire etc.) has an item copy of it.

Function to draw items is `lh.drawItem(id, options)`.

`id` is a namespaced item id, `options` is [IconOptions](/options/icon-options)

### Example
```lua
lh.drawItem("minecraft:diamond_sword", {
    scale = 2,
    newLine = true, -- no lh.drawItemln
})
lh.drawItem("minecraft:netherite_block", {
    opacity = 0.5
})
-- You can draw modded too!
lh.drawItem("mekanism:atomic_disassembler")
lh.drawItem("artifacts:infinity_ham")
```

:::tip
IDs like these are generated dynamically, so you don't need to write them blindly. You need an editor with Lua language server though.
:::

## ItemStack
This is an [item](#item), but better. This draws actual item stacks from your inventory (or your imagination). 

You should use `lh.drawStack(stack, options)`.

`stack` is an [ItemStack](/models/item-stack) [model](/basics/working-with-game-data/#models). And `options` is [StackOptions](/options/stack-options)

### Examples
```lua
local chestplate = lh.slots.chest
lh.drawStack(chestplate, {
    showGlint = false, -- Won't show glint even if it's enchanted
})
local imaginaryItem = {
    id = "minecraft:diamond_sword", -- required
    count = 99, -- optional
    enchantments = { -- optional
        ["minecraft:sharpness"]: 5, -- If you don't know, [] is to make strings 
        ["minecraft:protection"]: 4, -- with ":", keys without breaking
    }
lh.drawStack(imaginaryItem)
}
```
And yeah you can draw 99 diamond swords.

There's also a cool option called `drawAir`. This useful when making inventory overlays or hotbars with sections instead of canvases.
```lua
local inventory = lh.slots.inventory
for index, value in ipairs(inventory) do
    lh.drawStack(value, {
        drawAir = true,
        newLine = index % 9 == 0
    })
end
```
This reserves the space of `minecraft:air` instead of skipping it, so the spaces on your inventory is drawn too.

## Texture
This is a literal texture, more low level. You may be able to draw a diamond as an item, but what if you want to draw a random thing?

`lh.drawTexture(path, options)` is the function for this element.

`path` is the texture path. It can be in two ways:
1. **Namespaced path:** `minecraft:textures/misc/pumpkinblur.png`
2. **Relative path (for [Hudpacks](/miscellaneous/hudpacks/); no namespace):** `icons/x.png`

`options` is [TextureOptions](/options/texture-options).

### Examples
Let's say you want to draw the speed effect's icon when you are running
```lua
if lh.player.sprinting then
    lh.drawTexture("minecraft:textures/mob_effect/speed.png")
end
```
Here 

`minecraft:textures/mob_effect/speed.png`

turns into

`assets/minecraft/textures/mob_effect/speed.png`

So here's the LuaHUD logo:
```lua
lh.drawTexture("luahud:icon.png") -- assets/luahud/icon.png
```

# 3D Elements
3D elements are drawn directly as references to real world. For example, when you draw your own player; the one on your screen walks as you do. 
But you can easily draw a non-existent mob or block too.

They have yaw, pitch and roll options to turn them however you want.

## Block
This is an actual, placed block.

You can draw it with: `lh.drawBlock(block, options)`

`block` is a [Block](/models/placed-block/), and `options` is [BlockOptions](/options/block-options)

*Block options and drawing doesn't feel very complete (still somehow working) yet.*

Let's draw the target block
```lua
local targetBlock = lh.facing.getTargetBlock(10, true) -- at most 10 blocks away, see through entities and fluids
if targetBlock ~= nil then -- getTargetBlock returns nil instead of "minecraft:air"
    lh.drawBlock(targetBlock, {
        scale = 3,
        showBreakOverlay = true,
        newLine = true,
    })
    lh.drawln(targetBlock.name)
    lh.drawln(string.format("%d %d %d", targetBlock.x, targetBlock.y, targetBlock.z))
    lh.drawln(string.format("Break: %2.f%%", targetBlock.breakProgress * 100))
end
```
I know these HUDs are pretty ugly, but I'm trying to show you a lot of features at the same time. You can make things way better than these things.

## Entity
I'm bored of saying *"this is"*, but this is an Entity. A living one.

You draw it with `lh.drawEntity(entity, options)`.

Once again `entity` is [Entity](/models/entity), and `options` is [EntityOptions](/options/entity-options).

You can draw yourself too, because you are an entity too.
```lua
-- lh.player is `LocalPlayer`, which is a child of `Entity`.
lh.drawEntity(lh.player)
```

or draw what you're looking at
```lua
local targetEntity = lh.facing.getTargetEntity(nil, true) -- nil means exactly your reach (longer in creative mod for example)
if targetEntity ~= nil then -- nil check is important, because it returns nil if you're not looking into something
    lh.drawEntity(targetEntity)
end
```

or just draw a creeper on your screen because why not?
```lua
lh.drawEntity({
    id = "minecraft:creeper"
})
```

Now finally, continue to [Sections](/sections/sections), one of the coolest features after events.
