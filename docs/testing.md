# Quick Recall testing policy

This document defines the automated testing and runtime acceptance boundaries for Quick Recall.

## Testing principle

Check mod behavior with explicit inputs in automated tests. Verify interactions with Terraria and TerrariaModder in the installed game.

## Automated test boundary

The [QuickRecall.Tests](../tests/QuickRecall.Tests/QuickRecall.Tests.csproj) NUnit project contains one smoke test. [TestRunnerStarts](../tests/QuickRecall.Tests/Project/ProjectSmokeTests.cs) calls `Assert.Pass()` to check test discovery and execution. The test project has no production reference. Running it alone does not build the mod or test recall behavior. See the [development guide](development.md#tests) for the test command.

## Runtime acceptance boundary

Start away from the recall destination with a live character. Use the assigned shortcut (default **Alt + Q**) and begin with **Use Recall Potions** off.

1. **Recall item priority.** Carry a Shellphone, Cell Phone and mirror. Recall, then remove the winning item and repeat. Each Shellphone variant should use its normal destination. The Cell Phone should take priority over either mirror. To check equal priority, put two Shellphones set to different destinations outside the hotbar. Recall, swap their slots and repeat. Each time, the destination should match the first Shellphone in inventory order.
2. **Potion use.** With one Recall Potion outside the hotbar and no reusable item, press the shortcut. Expect “No usable recall item found.” Enable **Use Recall Potions** and repeat. The character should teleport, consume the last potion and return to the previous valid selection. Add a fresh Recall Potion and a mirror, then repeat. The mirror should perform the recall and the potion should stay in the inventory.
3. **Selection restoration.** Start with a non-hotbar item selected and a mirror in a different slot from the saved hotbar choice. After recall, the original item should be selected. Clearing that selection should reveal the original hotbar choice. If the original inventory slot empties, only the hotbar choice should return. Repeat with a manual hotbar change or reselect the current slot during the operation. The player's choice should take precedence.
4. **Cursor and Auto Pause.** Hold an item on the cursor, press the shortcut and release the item. The character should stay in place. Repeat by picking up an item after recall is queued, including during Auto Pause. Putting the item down and resuming should never trigger a delayed recall. With the cursor empty throughout, a request queued before pausing should resume normally.
5. **Fullscreen map and blocked input.** With an empty cursor and gameplay running, press the shortcut on the fullscreen map. Also open the map after queuing recall. Both should teleport normally. Repeat with the settings window open, the game unfocused or the Drill Containment Unit mounted. A fresh press should have no effect there or while paused. Enter a blocked context after queuing recall while gameplay updates are still advancing. Returning to gameplay should not trigger a delayed use. Mounting the unit during a queued use should leave the drill inactive.
6. **Busy player and interrupted requests.** Queue recall while selection is buffered or Smart Select is active, then press the shortcut again. Once selection is available, the item should activate once. If its animation has already started, there should be no second activation. Move the queued item out of its slot and leave the slot empty or replace it with a different item type. That request should be cancelled. Disabling potions while a potion is queued should also cancel its use. Where reproducible, keep selection blocked for 300 gameplay updates. The pending use and any subsequent restoration each have their own 300-update limit. A fresh shortcut should work after both have cleared.
7. **World and input cleanup.** Interrupt a pending action by leaving the world or through player death. After re-entry or respawn, the earlier request should have no effect and ordinary item use and slot changes should work. Restart Terraria after changing the potion setting or rebinding the shortcut. The saved preferences should still apply and one press should trigger at most one recall.

## Adding tests

Add an automated test when explicit inputs can demonstrate a new rule or reproduce a bug. For behavior that depends on the game, document the setup, action, and expected result in the relevant in-game scenario.