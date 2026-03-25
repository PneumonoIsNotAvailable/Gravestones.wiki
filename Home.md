This is up-to-date as of Version 1.3.0

# Welcome to the Gravestones Wiki!

## About
Gravestones adds blocks which store your items on death.

It's a fairly standard grave mod, but with nicer, vanilla-style textures,
extra config options to help tailor the mod to specific servers, and the option to use gravestones in builds.

The mod also features an optional Gravestone Decay mechanic,
for players that find having their items be completely safe to be too easy.

**See the [features page](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Features)
for details about the mod's features, including Gravestone Decay.**

**See the [configs page](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Configs)
for information on the config options the mod provides.**

**See the [commands page](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Commands)
for instructions on how to use the mod's commands.**

If you find any bugs, have any suggestions, or notice any issues with the Wiki,
please create an [issue report](https://github.com/PneumonoIsNotAvailable/Gravestones/issues).

## Compatibility
Gravestones has built-in support for Trinkets, Accessories, Backpacked, Galosphere, Spelunkery, Resource Backpacks,
and several mods with Soulbound enchantments. A number of other mods have also added their own support for this one.

If you are using Accessories and Trinkets together, make sure to also install Accessories Compat Layer,
or Trinkets items will not be placed into gravestones correctly.

More mods will be added in the future, as people request them. If you have any specific requests, please create an
[issue report](https://github.com/PneumonoIsNotAvailable/Gravestones/issues).

There isn't a way to have Gravestones work for every Soulbound enchantment universally,
so support has to be individually added for each mod.
Please create an issue report if you find an unsupported mod!

If you have datapack or mod knowledge, you can add support for mods yourself!
See the Developers section below for more information.

## Developers
Gravestones has been designed to make adding support for other mods as easy as possible.
For simple features, such as items or enchantments that do something special on death,
it's easy for players to add support themselves if they know how to use datapack tags.
Several events as well as the gravestone data type system exist for more complex situations that require actual code.

See the [developers page](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Developers)
for more detailed information.

## Translations
| Language             | Status          | Credit              | Notes                            |
|----------------------|-----------------|---------------------|----------------------------------|
| English              | Maintained      | Pneumono            |                                  |
| LOLCAT               | Maintained      | Pneumono            |                                  |
| Pirate Speak         | Maintained      | Pneumono            |                                  |
| Brazilian Portuguese | Mostly complete | JulioAzvd           | Missing 'Damage to Break' config |
| Russian              | Mostly complete | FO13E               | Missing several configs          |
| Ukrainian            | Mostly complete | StarmanMine142      | Missing several configs          |
| Simplified Chinese   | Outdated        | EastMonster         |                                  |
| Traditional Chinese  | Outdated        | dirtTW, EastMonster |                                  |

Only English and the English-based joke languages are guaranteed to be up-to-date,
since they're the only ones I'm able to translate myself.
Other languages may be kept up-to-date by volunteers, but there is no guarantee that they will stay that way.

If you're able to translate Gravestones into a different language,
please create a [pull request](https://github.com/PneumonoIsNotAvailable/Gravestones/pulls) and do so!
Create a copy of the `en_us.json` file
[here](https://github.com/PneumonoIsNotAvailable/Gravestones/blob/master/src/main/resources/assets/gravestones/lang/en_us.json),
and rename it to the appropriate locale code (viewable on the [Minecraft Wiki](https://minecraft.wiki/w/Language)).
Then simply go through all the English phrases and translate them.

Please do the same for
[PneumonoCore](https://github.com/PneumonoIsNotAvailable/PneumonoCore/blob/master/src/main/resources/assets/pneumonocore/lang/en_us.json),
since Gravestones' config menu uses it, and without it the config menu will only be partially translated.

## Dependencies
Gravestones depends on my core mod, [PneumonoCore](https://modrinth.com/project/ZLKQjA7t).