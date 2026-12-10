---
title: Hudpacks
description: Install or create a LuaHUD hudpack with Lua modules, PNG textures, and in-game settings.
sidebar:
  order: 20
---

A hudpack is a shareable LuaHUD profile that can bundle Lua modules, PNG textures, and settings.

## Install a hudpack

Put the hudpack folder or `.zip` file directly in `config/luahud/profiles/` in your Minecraft instance. You can find the LuaHUD config folder using **Open Folder** in the [LuaHUD menu](/getting-started/accessing-files/). Enable the pack in the profile list and use the gear icon on its row to edit its settings.

## Create a hudpack

Put `pack.json` and `main.lua` at the root of your pack folder. When sharing it as a ZIP, archive the contents so that both files are at the root of the ZIP.

```text
MyHud/
├── pack.json
├── main.lua
├── widgets/
│   └── health.lua
└── assets/
    └── icons/
        └── heart.png
```

`pack.json` must contain `"packFormat": 1`. The `settings` array is optional.

```json title="pack.json"
{
  "packFormat": 1,
  "settings": [
    { "key": "showTitle", "label": "Show title", "type": "boolean", "default": true }
  ]
}
```

LuaHUD runs `main.lua` when it loads the pack. You can move an existing profile's code into this file.

```lua title="main.lua"
if lh.settings.get("showTitle") then
    lh.draw("My HUD")
end
```

- **Settings** use a unique `key`, an in-game `label`, a `type` (`boolean`, `number`, or `string`), and a `default` of that type. `lh.settings.get(key)` returns the saved value or its default, and returns `nil` for an undeclared key.
- **Modules** are loaded from the pack using [require](/lua/modules/). For example, `require("widgets.health")` loads `widgets/health.lua`.
- **Textures** use paths relative to `assets/`. For example, `lh.drawTexture("icons/heart.png")` draws `assets/icons/heart.png`.
