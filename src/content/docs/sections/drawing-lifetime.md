---
title: Drawing Lifetime
description: todo
sidebar:
  order: 40
---

LuaHUD draws the HUD by [Sections](/sections/sections). At some point, they need to be *cleared*, so the hud updates, or the HUD just disappears.

Normally it clears the old section when the same callback runs again (section or output doesn't matter; only the callback):
```lua
lh.on("death", function(death)
    lh.section({
        anchor = "topcenter",
        offsety = 30,
    })
    lh.drawln(string.format("you died at §c%d §a%d §b%d", death.x, death.y, death.z))
end)
```


But it would be annoying to have a death notification hours after you get your items back.

To make it disappear after some time, you can use `duration`.

```lua
lh.on("death", function(death)
    lh.section({
        anchor = "topcenter",
        offsety = 30,
        duration = 60
    })
    lh.drawln(string.format("you died at §c%d §a%d §b%d", death.x, death.y, death.z))
end)
```

Now, it goes away after 60 **seconds** instead of staying forever (and being replaced after the next death).

But what if you die again in 60 seconds? I know that this is not the best example to explain this. Maybe imagine you're making a pickup indicator.

If the callback runs again before the duration ends, the new section is drawn onto the old one, because it doesn't know it's the same section.

We can fix that by giving the section an **id**. Naming is not a big deal, any string is ok.

```lua
lh.on("death", function(death)
    lh.section({
        id = "death-indicator",
        anchor = "topcenter",
        offsety = 30,
        duration = 60,
    })
    lh.drawln(string.format("you died at §c%d §a%d §b%d", death.x, death.y, death.z))
end)
```
Now when this section is drawn, it replaces ***ANY*** section with the same id.
