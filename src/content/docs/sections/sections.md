---
title: Sections
description: Organize your LuaHUD drawings into sections and control where groups of elements appear on screen.
sidebar:
  order: 10
---

A section is a group of rows with its position and drawing defaults.

You can call `lh.section()` with [SectionOptions](/options/section-options) to start one.

All following calls belong to it unless you start another section or the callback ends.

```lua
lh.section({
    anchor = "topLeft",
    offsetX = 100,
    offsetY = 50,
})
lh.drawln("Hiii")
lh.drawln("Text 2")

-- An independent section starts here
lh.section({
    anchor = "topRight",
    rowAlign = "center",
    scale = 2
})
lh.drawln("Hii!")
lh.drawln("Text 2 but on ToPrİgHt")
```
These are two independent blocks. They don't care about each other and may overlap.

You don't need to close one to start  the other, but you can use `lh.section()` to return to defaults.
