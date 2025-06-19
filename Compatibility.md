Up-to-date as of version 1.1.1

# Compatibility
Gravestones has built-in support for Trinkets, several Soulbound enchantment mods, and Spelunkery's recovery compass changes.
More mods will be added in the future, if you have any specific requests please create an [issue report](https://github.com/PneumonoIsNotAvailable/Gravestones/issues).

This page contains information for datapack/modpack/mod developers about how to make their projects compatible with Gravestones.

### Item Skipping
Gravestones does not overwrite vanilla death code. Instead, it runs some code just before items are dropped normally, which takes the items out of the player's inventory and puts them into the gravestone.
However, sometimes items should be left for vanilla's item dropping to handle (for example, Curse of Vanishing items).
In this case, Gravestones simply ignores these items, and leaves vanilla to handle them.

If another mod adds an item with some kind of functionality on death (e.g. an item that stays with the player on death), it may be necessary for Gravestones to skip it.
In this case, developers can add it to the item tag `gravestones:skips_gravestones`, which makes gravestones ignore those items entirely, and lets them act as if the mod is not installed.
There is also a `gravestones:skips_gravestones` enchantment tag, for if an enchantment is what determines the item needing to be skipped.

## Mod-Specific Compat Features
Everything past this point is specific to mod developers!
### Adding Gravestones Support
To add support for Gravestones you first need to add it to your project. Add jitpack to your repositories in your `build.gradle`.
```
repositories {
	maven {
		url "https://jitpack.io"
	}
}
```
And then add Gravestones as a dependency.
```
dependencies {
	modImplementation "com.github.pneumonoisnotavailable:gravestones:${project.gravestones_version}"
}
```

### Advanced Item Skipping
If whether the item should be skipped or not is more complex (such as having an effect, or being in a dimension), a predicate can be registered with `GravestonesApi.registerItemSkipPredicate`.
If any registered predicates return true, the item is skipped by Gravestones.

Checking item skip predicates can be done by calling `GravestonesApi.shouldSkipItem(PlayerEntity, ItemStack)`.

Two item skip predicates are registered in `GravestonesRegistry`, which can be used as examples.
One is for the `gravestones:skips_gravestones` tags, and the other is for skipping enchantments with the `prevent_equipment_drop` component (such as Curse of Vanishing).

### Gravestone Data Types
If a mod adds custom slots, or some other data that should be stored in a gravestone, a `GravestoneDataType` should be registered with `GravestonesApi.registerDataType`.

Gravestone data types require 3 methods.
- `getDataToInsert(PlayerEntity)` is called when a new grave is created.
  - It should take the relevant data from the player and save it as an NBT element, which it should then return.
  - Vanilla inventory dropping still occurs after this is called, which means items/data should be removed from the player to prevent duplication.
  - If items are being saved, make sure to skip saving and removal of any items for which `GravestonesApi.shouldSkipItem(PlayerEntity, ItemStack)` returns true
- `onBreak(World, BlockPos, int, NbtElement)` is called when a gravestone is broken, including when it is collected normally.
  - It should read the data previously saved to the NBT element, and drop the contents on the floor.
  - During normal gravestone collection, this is called **after** `onCollect`, at which point data should already have been removed.
- `onCollect(PlayerEntity, int, NbtElement)` is called when a gravestone is collected by a player.
  - It should read the data previously saved to the NBT element, and return the contents to the player.
  - Where possible, contents should be put back in the same slot (or equivalent) as they were when the owner died.
  - The player collecting the gravestone might not be its owner, if Owner-Only Access is disabled in the configs or if commands have been used.

Two gravestone data types are registered in `GravestonesRegistry`, which can be used as examples.
`PlayerInventoryDataType` handles the player's inventory and equipment slots, and `ExperienceDataType` handles player experience.