# Quick Recall

![Quick Recall preview](assets/nexus/Preview.png)

**Use your recall items with a single shortcut, straight from your inventory.**

Quick Recall lets you use a recall item from your inventory with a configurable hotkey, without selecting the item manually. It uses the item's normal Terraria behavior to teleport your character.

## Features

- Automatically chooses an available item in this order: **Shellphone** (all four modes) → **Cell Phone** → **Magic Mirror / Ice Mirror** → **Recall Potion** (optional).
- When multiple items have the same priority, uses the first eligible one in the inventory.
- Restores your previously selected inventory slot and hotbar selection after use, unless you select a hotbar slot manually.
- Shows `No usable recall item found.` if no eligible recall item is available.

## How it works

Press the assigned shortcut with an empty cursor. You can use it on the fullscreen map while gameplay continues. Pausing, losing window focus, opening settings or riding the Drill Containment Unit blocks the shortcut. If you pick up an item on the cursor before a queued recall starts, the request is cancelled. Put the item down and press the shortcut again to recall.

Quick Recall finds the highest-priority eligible recall item in your inventory, waits until it can select and use that item, and lets Terraria perform its normal item action. A Shellphone uses its current mode. Recall Potions are considered only when their setting is enabled.

After use, the mod restores both your previously selected inventory slot and your hotbar selection when the game allows it. If you manually select a hotbar slot during the action, including reselecting the current slot, your choice takes precedence over the mod's restoration. Further shortcut presses are ignored while a use or restoration is pending.

## Controls

The default hotkey is **Alt + Q**.

Keybind can be configured through TerrariaModder.

## Settings

Press **F6** and select **Quick Recall** to open its settings.

- **Use Recall Potions** is off by default. Enable it to allow the mod to consume a Recall Potion when no reusable recall item is available.

## Requirements

- **Terraria 1.4.6** for Windows.
- **TerrariaModder Core 0.4.3 or newer.** Choose a compatible Core release from [Nexus Mods](https://www.nexusmods.com/terraria/mods/135?tab=files) or [GitHub Releases](https://github.com/Inidar1/terraria-modder/releases).
- [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).

## Installation

1. Close Terraria and install any missing dependencies listed under [Requirements](#requirements). For a manual TerrariaModder Core installation, extract the Core archive into the folder containing `Terraria.exe`.
2. Download the Quick Recall archive for your Terraria version.

   - On [Nexus Mods](https://www.nexusmods.com/terraria/mods/269?tab=files), select **Manual download** for the main file.
   - On the [latest GitHub release](https://github.com/EscarvalOokt/QuickRecall/releases/latest), download the packaged mod from **Assets**.

3. In your Terraria installation folder, open `TerrariaModder\mods\`. Create the `mods` folder if needed.
4. Open the mod archive and copy its `quick-recall` folder into `mods`. When updating, replace the existing `QuickRecall.dll` and `manifest.json` with the copies from the new archive.
5. Run `TerrariaInjector.exe` from the folder containing `Terraria.exe`, or launch the modded game from TerrariaModder Vault.
6. Enter a world with a Magic Mirror as the only recall item in your inventory. Move away from your spawn point, leave the cursor empty, and press **Alt + Q**. The mirror should return you to your spawn point.

After installation, the mod files should be in the following locations.

```text
Terraria\
├── Terraria.exe
├── TerrariaInjector.exe
└── TerrariaModder\
    └── mods\
        └── quick-recall\
            ├── QuickRecall.dll
            └── manifest.json
```

## Compatibility

### Existing characters and worlds

You can use Quick Recall with an existing character and world. It uses standard Terraria items and adds no custom items or world content.

### Removing the mod

Close Terraria and remove the `quick-recall` folder from `TerrariaModder\mods\`. You can continue playing with the same character and world without save cleanup.

### Multiplayer

The shortcut uses items from the local player's inventory. Multiplayer behavior has not been separately verified.

### Saved progress

Pending recall and selection restoration are cleared when you enter or leave a world. TerrariaModder saves the **Use Recall Potions** setting. A potion used by the shortcut is consumed through normal Terraria item use.

### Other mods

Other mods that change your selected item may interrupt a pending recall or selection restoration. The shortcut selects from the four groups of Terraria items listed above.

## Technical documentation

- [Development guide](docs/development.md)
- [Architecture](docs/architecture.md)
- [Testing policy](docs/testing.md)