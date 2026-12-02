---
title: Theming
description: Style LuaHUD sections with shared colors, opacity, shadows, and scale, and override options for individual elements.
sidebar:
  order: 30
---

This page is called *Theming* instead of *Styling* or *Style*, because every element can have its own style. But this brings a problem:

No one would want to apply the same background color every single time
```lua
lh.drawln("iFair is a great developer", { backgroundColor = 0 })
lh.drawln("I like his mod LuaHUD!", { backgroundColor = 0 })
lh.drawln("I think, it's the best HUD mod (based)", { backgroundColor = 0 })
lh.drawTexture("luahud:icon.png", { backgroundColor = 0, newLine = true })
lh.drawln("Look at this logo. It's better than {hud}", { backgroundColor = 0 })
```

You can just do
```lua
lh.section({
    backgroundColor = 0
})
lh.drawln("iFair is a great developer")
lh.drawln("I like his mod LuaHUD!",)
lh.drawln("I think, it's the best HUD mod (based)")
lh.drawTexture("luahud:icon.png", { newLine = true })
lh.drawln("Look at this logo. It's better than {hud}")
```

And it's not only the `backgroundColor`.

| Option | Type | Default | Affects Whom | How | As |
|-|-|-|-|-|-|
| backgroundColor | [Color](todo:I-am-going-to-make-this-to-(integer-or-string)-an-alias-with-a-description) | `0x80000000` | every element | default | *same* |
| iconScale | >0 | `1` | Icons | multiplication | scale |
| opacity | >0, (actually 0-1) | `1` | every element | multiplication | *same* |
| scale | >0 | `1` | all section | - | - |
| textShadow | `boolean` | `true` | Text | default | shadow
| textScale | >0 | `1` | Text | multiplication | scale |
| visible | `boolean` | `true` | all section | - | - |
| offsetX and offsetY (layout) | `number` | `0` | every element | addition | *same* |

I know this table looks confusing as hell, but everything is logical here.

Except `scale` and `visible` options, all of them affect some elements in some way.

For example:
```lua
lh.section({
    anchor = "topCenter",
    offsetY = 50,
    opacity = 0.5,
    textShadow = true,
    iconScale = 2,
})

-- opacity became 1 again because it's multiplied. Shadow isn't touched so true.
lh.drawln("I ran out of text ideas", { opacity = 2 })

-- opacity is a quarter. iconScale (scale) is 2.
lh.drawStack(lh.slots.chest, { opacity = 0.5, scale = 1 })

-- textShadow (shadow) is overwritten. OffsetY is 80+50 = 130)
lh.drawln("Why does .mdx have a different comment style?", { shadow = false, offsetY = 80 }
```

Now continue with [Drawing Lifetime](/sections/drawing-lifetime) to understand how LuaHUD actually handles drawing cycle.
