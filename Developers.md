This is up-to-date as of Version 1.3.0

# Developers
This page contains information for datapack/modpack/mod developers about how to make their projects compatible with Gravestones.

# Important Concepts

### Item Skipping
Gravestones does not overwrite vanilla death code. Instead, it runs some code just before items are dropped normally,
which takes the items out of the player's inventory and inserts them into the gravestone,
after which death code from vanilla as well as other mods will run.

Sometimes, items should be left for vanilla or another mod to handle
(for example, Curse of Vanishing items, or a modded item that stays with the player on death).
In this case, Gravestones simply ignores these items, leaving them for vanilla/the other mod to deal with.

A significant number of mods will be able to simply add item skipping for certain items,
and without any further effort will be compatible with Gravestones.

# Datapack Compat Features

Gravestones adds several tags that make compat with some mods possible using only datapack features.

The item and enchantment tags `gravestones:skips_gravestones`
can be used to skip certain items or items with certain enchantments.
Enchantment tags do not work in some older versions.

The block tag `gravestones:gravestone_irreplaceable`
can be used to prevent certain blocks from being replaced by Gravestones.
Gravestones automatically checks that blocks have a hardness above 0 and a blast resistance under 3600000.
If a modded block already fulfills one of those criteria, this tag is not needed.

# Mod-Specific Compat Features

Gravestones has an API for mod developers to add support for more complex mods.
The documentation in the mod itself goes into more detail and is likely more up-to-date,
but this can be used as a general guide for what features are available.

`GravestonesAPIUsages` contains several callback listeners and two gravestone data types used by Gravestones itself,
which can be used as examples.

As of 1.3.0, in preparation for the discontinuation of Yarn mappings,
the mod has migrated to Mojang mappings, and so this wiki now uses names from 1.21.11 Mojang mappings.

## Adding Gravestones Support
To add support for Gravestones you first need to add it to your project.
Add Modrinth Maven to your repositories in your `build.gradle`,
and then add Gravestones and PneumonoCore (one of Gravestones' dependencies) to your dependencies.
```
repositories {
	maven {
		url "https://api.modrinth.com/maven"
	}
}

dependencies {
	modImplementation "maven.modrinth:pneumono_gravestones:${project.gravestones_version}"
	modImplementation "maven.modrinth:pneumono_core:${project.pneumono_core_version}"
}
```
Make sure to replace the Gravestones and PneumonoCore versions,
or add `gravestones_version` and `pneumono_core_version` to `gradle.properties`.
You can see what the latest version is on Modrinth:
[Gravestones](https://modrinth.com/mod/pneumono_gravestones/versions),
[PneumonoCore](https://modrinth.com/mod/pneumono_core/versions)

## Skipped Enchantments

A "Skipped Enchantment" can be registered using `GravestonesApi.addSkippedEnchantment`.
This functions identically to adding it to the `gravestones:skips_gravestones` tag,
but will work even in versions where enchantment tags are not supported.
Enchantment tags should be used instead of this where possible.

## Gravestone Data Types
If a mod adds custom slots, or some other data that should be stored in a gravestone,
a `GravestoneDataType` can be used and should be registered with `GravestonesApi.registerDataType`.

When serializing data to an `Tag`, remember to use the `DynamicOps` instance provided
rather than using `NbtOps.INSTANCE` directly, or any data that uses dynamic registries (e.g. enchantments) will fail to serialize.

Gravestone data types must override 3 methods:
- `writeData(CompoundTag, Player)` is called when a new grave is created.
    - It should take the relevant data from the player and save it to the `CompoundTag`.
    - Vanilla/modded inventory dropping still occurs after this is called,
      which means items/data must be removed from the player to prevent duplication.
    - If items are being saved, make sure to call `GravestonesApi.onInsertItem`,
      and to skip saving and removal of any items for which `GravestonesApi.shouldSkipItem` returns true.
      - `GravestonesApi.onInsertItem(Player, ItemStack, Identifier)`
        should be used whenever the item has been taken from a distinct slot.
        This allows other mods to skip items based on specific slots.
- `onBreak(CompoundTag, Level, BlockPos, int)` is called when a gravestone is broken, except for when it is collected normally.
    - It should read the previously saved data using the `CompoundTag`, and drop the contents on the floor if applicable.
    - If experience is involved, `GravestonesApi.getDecayedExperience` should be used,
      so that Gravestones' experience-related configs still function as intended.
- `onCollect(CompoundTag, Player, int)` is called when a gravestone is collected by a player.
    - It should read the previously saved data using the `CompoundTag`, and return the contents to the player.
    - If experience is involved, `GravestonesApi.getDecayedExperience` should be used,
      so that Gravestones' experience-related configs still function as intended.
    - If applicable, contents should be put back in the same slot (or equivalent) as they were when the owner died.
    - Remember that the player collecting the gravestone might not be its owner,
      depending on configs or if commands have been used.

## Events

Gravestones adds several events to help change behavior where necessary.

`InsertGravestoneItemCallback` is now deprecated,
and any mods still using it should switch to `SkipItemCallback` or `OnInsertItemCallback`.

### SkipItemCallback
Allows running code to determine if an item should be skipped.
Returning `true` skips the item stack.
Returning `false` falls back to other listeners.

The `gravestones:skips_gravestones` tags should be used instead of this where possible.

### OnInsertItemCallback
Allows running code for each item stack inserted into a gravestone.

The `gravestones:skips_gravestones` tags should be used instead of this where possible.

### CancelGravestonePlacementCallback
Allows gravestone placement to be cancelled under certain conditions.
Returning `true` cancels placement, causing items to be dropped on the floor like in vanilla.
Returning `false` falls back to other listeners.

### GravestonePlacedCallback
Allows running code after the gravestone is placed.

### GravestoneCollectedCallback
Allows running code after the gravestone is collected.

### PositionValidationCallback
Allows blocking gravestones from being placed in certain invalid positions or replacing certain blocks.
Returning `true` falls back to other listeners.
Returning `false` marks the position as invalid.

The `gravestones:gravestone_irreplaceable` block tag should be used instead of this where possible.
If a large area (e.g. a structure or dimension) is invalid, `RedirectGravestonePostionCallback` should be used instead.

### RedirectGravestonePositionCallback
Allows changing where gravestones are placed under certain conditions, including placing them in a different dimension.
Returning a `GlobalPos` redirects the gravestone placement to a different location,
and returning `null` falls back to other listeners.