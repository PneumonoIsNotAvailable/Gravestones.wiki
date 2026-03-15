This is up-to-date as of Version 1.3.0

# Configs
In singleplayer, it's recommended to use the in-game config menu, accessible through [Mod Menu](https://modrinth.com/project/mOgUt4GM).
However, on servers, you need to manually edit the config file.
It's stored in the fabric config folder and named `gravestones.json`.

Some of these configs require server reloads or restarts when changed.

## Decay Configs
For an explanation of Gravestone decay, see the [decay](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Features#decay)
section of the features page.

**Decay with Deaths** - (true/false)
- Toggles whether gravestones decay as a result of subsequent deaths.

**Decay with Time** - (true/false)
- Toggles whether gravestones decay as a result of time passing.

**Decay Time** - (time)
- Controls how long it takes for a gravestone to take 1 unit of damage.
- It will take this amount of time multiplied by the Damage to Break (see below config) for a gravestone to fully break.
- If you're editing the config file manually, the time is measured in ticks.

**Decay Time Type** - (ticks/real time)
- Controls whether gravestone age is measured through the amount of ticks that have passed on the server,
  or through real-world time.
- Gravestone age will still increase when the server is closed if it is measured through real time.
- Gravestone age can be slightly inaccurate due to lag if it is measured through server ticks.
- If you're editing the config file manually, the accepted values are `REAL_TIME` and `TICKS`.

**Damage to Break** - (number)
- Controls how many units of damage a gravestone can take before breaking.
- If you're editing the config file manually, the accepted values are any whole number from 1 to 20.

**Aesthetic Decay** - (true/false)
- Toggles whether gravestone decay does not have gameplay affects.
- For example, when enabled gravestones will not break and the Experience Decay config will have no effect.

## Experience Configs
**Store Experience** - (true/false)
- Toggles whether gravestones store player experience.
- Other experience configs have no effect if this is disabled.

**Experience Cap** - (true/false)
- Toggles whether experience is capped at 100 points (slightly above 7 levels) like it is in vanilla.

**Experience Kept** - (see below)
- Controls how much experience is kept on death.
- Can be set to 100%, 75%, 66%, 50%, 33%, 25%, and "Vanilla".
- If set to "Vanilla", you keep 7 XP points (the amount needed to go from level 0 to level 1) per level you reached.
- If you're editing the config file manually, the accepted values are
  `ALL`, `THREE_QUARTERS`, `TWO_THIRDS`, `HALF`, `ONE_THIRD`, `ONE_QUARTER`, and `VANILLA`.

**Experience Decay** - (true/false)
- Toggles whether experience is lost with each decay stage.
- If enabled, the experience saved in the gravestone (as determined by the Experience Kept config)
  is divided by the decay stage of the gravestone on collection.
  - At stage 1, experience/1 = 100%
  - At stage 2, experience/2 = 50%
  - At stage 3, experience/3 = 33%
  - And so on

**Drop Experience** - (true/false)
- Toggles whether experience is dropped on the ground as orbs on collection or given directly to the player.
- If given directly to the player, Mending enchanted items will not take any of the recovered XP.

## Multiplayer Configs
These configs primarily affect multiplayer gameplay, but still have some impacts in singleplayer.

**Owner-Only Access** - (true/false)
- Toggles whether gravestones can only be accessed by their owner.
- If disabled, other players are free to loot items from gravestones that aren't theirs.

**Broadcast Collection** - (true/false)
- Toggles whether players can see in chat when a player collects their grave.
- If Broadcast Coordinates in Chat is enabled, also sends the coordinates of the collected grave.

**Broadcast Coordinates** - (true/false)
- Toggles whether players can see the coordinates of a gravestone in chat when a player dies.

## Miscellaneous Configs
**Aesthetic Gravestones** - (true/false)
- Toggles whether aesthetic gravestones are obtainable.

**Spawn Skeletons** - (true/false)
- Toggles whether gravestones periodically spawn skeletons when their owner is nearby.
- For a more detailed explanation see the [gravestone skeletons](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Features#gravestone-skeletons)
  section of the features page.

**Spawn Gravestones in Creative** - (true/false)
- Toggles whether gravestones will be placed for Creative Mode players.

**Spawn Gravestones with Keep Inventory** - (true/false)
- Toggles whether gravestones will be placed if Keep Inventory is enabled.
- This primarily exists for compat with mods that change Keep Inventory.
- If this config is set to true, Gravestones will still take items from the player inventory, effectively nullifying Keep Inventory.

**Show Heads** - (true/false)
- Toggles whether dead player's heads are visible at the feet of gravestones.
- Is a client-side configuration.
- Does not affect aesthetic gravestones.

**Time Format** - (see below)
- Controls what format the death dates on Gravestones are shown in.
- Can be set to MM/DD/YYYY, DD/MM/YYYY, or YYYY/MM/DD.
- Is a client-side configuration.
- Doesn't affect dates written on Aesthetic Gravestones, for obvious reasons.
- If you're editing the config file manually, the accepted values are `MMDDYYYY`, `DDMMYYYY`, and `YYYYMMDD`.

**Console Info** - (true/false)
- Toggles whether detailed information about graves is logged in the console on player death.
- This primarily exists for debugging purposes, but server owners may find the extra information useful.
