---
title: Accessing Files
description: Find your LuaHUD profile folder, open the in-game mod menu, and manage Lua files with automatic reloading and generated API definitions for your editor.
sidebar:
  order: 3
---

*I wrote `luahud/...` instead of `<minecraft directory>/config/luahud/...` below to avoid repetition.*

To open the mod screen:

- Press **H** in-game (the default keybind), or
- Open LuaHUD through [Mod Menu](https://modrinth.com/mod/modmenu).

![LuaHUD Menu. References on top left, buttons on top right, list of profiles in the middle, and "Open Folder" and "Done" buttons on the bottom](../../../assets/menu.png)

:::tip
Use the mod screen to rename, otherwise profile settings may reset.
:::

## Config Folder
Click to **Open Folder** button on the screen, or find the `minecraft/config/luahud/`

**In this folder, there are 3 directories:**
- `api`: This is where your api definitions are
- `profiles`:  Your ordinary profiles are here
- `system`: Here are the special profiles that LuaHUD uses itself. See more about [System Profiles](todo)

---

:::caution
You should open directly the `luahud/` folder in your editor instead of `luahud/profiles/` or a singular profile. Otherwise you won't see the API definitions.
:::

Now continue to [About Lua](/lua/about-lua).
