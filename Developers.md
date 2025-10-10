Up-to-date as of version 1.2.0

# Developers
This page contains information for datapack/modpack/mod developers about how to make their projects compatible with Gravestones.

# Datapack Compat Features

Gravestones adds several tags that make compat with some mods possible using only datapacks.

### Item Skipping
Gravestones does not overwrite vanilla death code. Instead, it runs some code just before items are dropped normally,
which takes the items out of the player's inventory and puts them into the gravestone.

However, sometimes items should be left for vanilla or another mod to handle (for example, Curse of Vanishing items).
In this case, Gravestones simply ignores these items, and leaves vanilla to handle them.

If another mod adds an item with some kind of functionality on death (e.g. an item that stays with the player on death),
it may be necessary for Gravestones to skip it.
In this case, developers can add it to the item tag `gravestones:skips_gravestones`,
which makes gravestones ignore those items entirely, and lets them act as if the mod is not installed.

There is also a `gravestones:skips_gravestones` enchantment tag in minecraft versions above and including 1.21.1,
for if an enchantment is what determines the item needing to be skipped.

### Irreplaceability
Gravestones has a `gravestones:gravestone_irreplaceable` block tag,
which prevents blocks in it from being replaced by Gravestones.

Gravestones automatically checks that blocks have a hardness above 0 and a blast resistance under 3600000.
If modded blocks already fulfill one of those criteria, this tag is not needed.

# Mod-Specific Compat Features

Gravestones has an API for mod developers to add support for more complex mods.
The documentation in the mod itself goes into more detail and is likely more up-to-date.

`GravestonesRegistry` contains several callback listeners and two gravestone data types which can be used as examples.

### Adding Gravestones Support
To add support for Gravestones you first need to add it to your project.
Add Modrinth Maven to your repositories in your `build.gradle`, and then add Gravestones to your dependencies.
```
repositories {
	maven {
		url "https://api.modrinth.com/maven"
	}
}

dependencies {
	modImplementation "maven.modrinth:pneumono_gravestones:${project.gravestones_version}"
}
```
Make sure to replace the gravestones version or add `gravestones_version` to `gradle.properties`.
See the [Releases](https://github.com/PneumonoIsNotAvailable/Gravestones/releases) section for the latest versions.

## Events

Gravestones adds several events to help change behavior where necessary.

### InsertGravestoneItemCallback
Allows running code for each item stack inserted into a gravestone.
Returning `true` skips the item stack.

The `gravestones:skips_gravestones` tags should be used instead of this where possible.

### CancelGravestonePlacementCallback
Allows gravestone placement to be cancelled under certain conditions.
Returning `true` cancels placement, causing items to be dropped on the floor like in vanilla.

### GravestonePlacedCallback
Allows running code after the gravestone is placed.

### GravestoneCollectedCallback
Allows running code after the gravestone is collected.

### PositionValidationCallback
Allows blocking gravestones from being placed in certain invalid positions or replacing certain blocks.
Returning `false` marks the position as invalid.

The `gravestones:gravestone_irreplaceable` block tag should be used instead of this where possible.
If a large area (e.g. a structure or dimension) is invalid, `RedirectGravestonePostionCallback` should be used instead.

### RedirectGravestonePositionCallback
Allows changing where gravestones are placed under certain conditions, including placing them in a different dimension.
Returning a `GlobalPos` redirects the gravestone placement to a different location,
and returning `null` falls back to further processing.

## Gravestone Data Types
If a mod adds custom slots, or some other data that should be stored in a gravestone,
a `GravestoneDataType` can be used and should be registered with `GravestonesApi.registerDataType`.

When serializing data to an `NbtElement`, remember to use the `DynamicOps` instance provided
rather than using `NbtOps.INSTANCE` directly, or any data that uses dynamic registries (e.g. enchantments) will fail to serialize.

Gravestone data types must override 3 methods:
- `writeData(NbtCompound, PlayerEntity)` is called when a new grave is created.
    - It should take the relevant data from the player and save it to the `NbtCompound`.
    - Vanilla inventory dropping still occurs after this is called,
      which means items/data should be removed from the player to prevent duplication.
    - If items are being saved, make sure to skip saving and removal of any items for which
      `GravestonesApi.shouldSkipItem(PlayerEntity, ItemStack)` returns true
- `onBreak(NbtCompound, World, BlockPos, int)` is called when a gravestone is broken, except for when it is collected normally.
    - It should read the previously saved data using the `NbtCompound`, and drop the contents on the floor.
- `onCollect(NbtCompound, PlayerEntity, int)` is called when a gravestone is collected by a player.
    - It should read the previously saved data using the `NbtCompound`, and return the contents to the player.
    - Where possible, contents should be put back in the same slot (or equivalent) as they were when the owner died.
    - The player collecting the gravestone might not be its owner,
      if Owner-Only Access is disabled in the configs or if commands have been used.