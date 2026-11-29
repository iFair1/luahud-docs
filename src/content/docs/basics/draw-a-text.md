---
title: Draw a Text
description: todo
sidebar:
  order: 20
---

## Hello World

After creating a profile, you can start drawing things.

Let's start with the classic, `"Hello, World!"`:
```lua
lh.draw("Hello, World")
```
![Hello World text](../../../assets/hello-world.png)

In this code:

`lh` is the global API for LuaHUD. See [API](/api) to explore it.

`draw()` is the function that lets you draw texts on the screen.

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
