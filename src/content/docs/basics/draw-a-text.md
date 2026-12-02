---
title: Draw a Text
description: Draw text in your Minecraft HUD with LuaHUD and learn how to arrange text across multiple rows.
sidebar:
  order: 20
---

## Hello World

After creating a profile, you can start drawing things.

Let's start with the classic, `"Hello, World!"`:
```lua
lh.draw("Hello, World")
```
![Hello World text](@assets/hello-world.png)

`lh.draw()` is the function that draws text on the screen.

## Rows
Let's add another row:
```lua
lh.drawln("Hello, World!") -- Use lh.drawln instead of lh.draw to add a new line
lh.draw("Hello, " .. lh.player.name)
```
or you can do
```lua
lh.draw("Hello, World!")
lh.newline()
lh.draw("Hello, " .. lh.player.name)
```

Now continue to [Working with Game Data](/basics/working-with-game-data) for making these HUDs useful.
