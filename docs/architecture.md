# Quick Recall architecture

This document describes the runtime behavior of Quick Recall and the responsibilities of its components.

## Sources of truth

- The [manifest](../mod/manifest.json) declares runtime requirements. The [production project](../src/QuickRecall.csproj) defines the build target and references.
- Terraria and TerrariaModder define the external APIs. The production source defines how the mod uses them, and the [configuration model](../src/QuickRecallConfig.cs) defines its settings.
- The [development guide](development.md) covers local setup, build, and test commands. The [testing policy](testing.md) describes automated coverage and in-game checks.

## Runtime baseline

- The manifest for version `1.1.0` specifies Terraria `1.4.6` and TerrariaModder Core `>=0.4.3`.
- The tested Windows configuration used Terraria `1.4.6.1` and Core `0.4.3`.
- The production project builds `QuickRecall.dll` for .NET Framework 4.8 and references Terraria, TerrariaModder Core, Harmony, XNA Game, and XNA Content Pipeline.
- Recall operates on the active local player. The mod has no separate multiplayer synchronization.

## Runtime flow

1. The **Quick Recall** keybind (default **Alt + Q**) starts a request for a living local player with an empty cursor. It requires active gameplay, a closed settings window, and no pending use or restoration. The Drill Containment Unit blocks the shortcut. The shortcut also works on the fullscreen map while gameplay continues.
2. `FindRecallItemSlot` scans the inventory up to `Main.InventorySlotsTotal`, excluding the cursor slot and empty stacks. It prefers any Shellphone mode, then Cell Phone, then Magic Mirror or Ice Mirror, and finally Recall Potion when enabled. The first slot wins within a priority group. If the search finds no eligible item, the mod displays a chat message.
3. `FrameEvents.OnPostUpdate` rechecks the player, slot, item type, and eligibility before use. An item on the cursor cancels the request even during a pause. After clearing the cursor, the player must press the shortcut again to recall. With an empty cursor, the request waits while the game-update count is unchanged. Other blocked contexts cancel the request when gameplay advances.
4. Once selection overrides and buffered changes settle, the mod records the original selection and hotbar slot if it needs to select a different item. A later update confirms that the recall slot is actually selected. An item animation already in progress ends the request to avoid issuing a second use.
5. The mod sets `altFunctionUse` to `0` and asserts primary-use input for one call to `Player.ItemCheck()`. It restores the previous input flags in `finally`. Terraria determines the item's action, destination, and consumption. When the request ends, the mod schedules restoration if it still owns a temporary selection for the active player.

Pending use and restoration each have a budget of **300 game updates**, counted from `Main.GameUpdateCount`. A new restoration starts with its full budget even if several updates elapsed before it was scheduled.

## Selection ownership and restoration

A Harmony prefix registered under `quick-recall.selection-observer` on `Player.SelectedItemState.Select(int)` observes external selections of local hotbar slots 0–9 after the recall selection has been requested or while restoration is pending. A player or another component can reselect even the same hotbar slot to take control. Quick Recall marks its own calls to `Select` so the observer can distinguish them. It checks for an external choice before processing each frame and again after item use, so a choice made during `ItemCheck` also cancels pending work.

Restoration waits for temporary overrides and buffered changes to settle. While the temporary selection still matches, it requests the saved hotbar and original inventory slot as needed and checks that the game applied the change. Terraria can fall back to the hotbar after consuming the last item in a recall stack outside the hotbar. The mod allows that fallback, abandons restoration on an unrelated selection, and restores only the hotbar if the original slot outside the hotbar is now empty. Death or loss of the local player clears the pending operation.

## Configuration

TerrariaModder stores the client setting `ShouldUsePotions`. Quick Recall loads it at initialization and reloads it in `OnConfigChanged`. Disabling potions can cancel a queued Recall Potion when the mod next checks item eligibility. The [settings reference](../README.md#settings) describes the option and its default.

## Lifecycle

`Initialize` loads configuration, installs the selection observer, captures the game-update count, subscribes to `FrameEvents.OnPostUpdate`, and registers the keybind. Observer installation requires `Select(int)` and permits one active Quick Recall observer. If initialization fails, the mod disables the keybind if it was registered, runs its unload cleanup, and rethrows the error.

World load and unload clear pending work and reset the update-count baseline. Mod unload also releases observer ownership, unsubscribes from frame updates, and removes the mod's Harmony prefix.

## Project boundaries

- [QuickRecallMod](../src/QuickRecallMod.cs) owns item priority, pending requests, and temporary selection restoration. Pending requests and saved selections are kept in memory for the current world.
- Terraria owns inventory, selection buffering and overrides, item animation, and item use. Quick Recall uses these contracts without moving items between slots.
- TerrariaModder provides lifecycle callbacks, frame events, keybinds, logging, and configuration. Harmony supplies the selection observer.