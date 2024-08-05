# Welcome to the Gravestones Wiki!
This is up-to-date as of Version 1.0.9

Since the mod adds very little content in terms of items/blocks, this wiki is mostly just for explaining all the config options in more detail.

## Features
- **Gravestones**
  - Are placed when a player dies, and store their items.
  - Will destroy breakable blocks if a player dies within them, dropping the block as an item.
  - Will move to the nearest free space if a player dies within an unbreakable block, so Gravestones cannot be used for bedrock breaking.
  - Will spawn above/below world height if a player dies "out of bounds" and the Gravestone cannot be placed.
    - This is most likely to occur in the End, for obvious reasons.
    - This should work with modded dimensions that have varying world heights and depths.
  - Shows the name of the player and their time of death on the front of the Gravestone.
- **Aesthetic Gravestones**
  - Are craftable non-functional versions of the gravestones that spawn when you die, so that builders have the option to use them without having to die or worry about gravestone decay (if enabled)
  - Default aesthetic gravestones are crafted with soul sand, coarse dirt, stone, and stone slabs, and they can be "decayed" a stage by smelting in a furnace (similarly to obtaining cracked variants of bricks in vanilla)
  - In the future, it will be possible to write on them, however this has not yet been implemented.
- **A 'Gravestones Collected' statistic**

## Configs
IMPORTANT NOTE: some configurations are server-side, and some are client-side. Server-side configs affect gameplay, and the client will sync with the server's config values. Client-side configs are purely cosmetic, and each player can decide their values on their own.

### Decay Configs
Decay causes Gravestones to visually deteriorate over time until they breaks, dropping their items on the ground, at which point vanilla despawn rules apply, and you have 5 minutes spent with the chunk loaded to get your items.

Gravestones have 3 phases: default, chipped, and damaged (similarly to anvils). They progress through these stages as they decay, and the stages primarily serve as a visual indicator of how long you have left until the gravestone breaks.

Decay can be turned off entirely for a more forgiving experience, but note that if this is done it is possible for uncollected Gravestones to lie around forever.
- **Death Decay** _(true/false, server-side)_
  - Enables or disables Gravestones decaying on subsequent deaths.
  - Each death progresses the decay of all of a player's active Gravestones by 1 stage
- **Time Decay** _(true/false, server-side)_
  - Enables or disables Gravestones decaying over time.
  - If disabled, none of the other time decay configs take effect (for obvious reasons)
- **Time to Decay** _(amount of time, server-side)_
  - Allows setting the amount of time taken for a Gravestone to decay by one stage. Multiply this by 3 to get the total amount of time from spawning to breaking.
  - Can be set to any value within a very wide range, so Gravestones could even take real-life weeks to decay if you want.
  - If you're editing the config file manually, the time is measured in ticks, so the number will likely be very large.
- **Decay Time Measurement** _(in-game/real-life, server-side)_
  - Allows setting whether Gravestones decay over in-game time or real-life time.
  - Real-life time is more accurate, as it cannot be delayed by server lag, but in-game time will not pass if the server is down for any reason.
  - If you're editing the config file manually, the accepted values are `REAL_TIME` and `TICKS`.

### Experience Configs
- **Store Experience** _(true/false, server-side)_
  - Enables or disables Gravestones storing Experience.
  - If disabled, experience is simply dropped on the ground like a vanilla death.
  - If disabled, none of the other experience configs take effect.
- **Experience Cap** _(true/false, server-side)_
  - Enables or disables the 100 XP point cap that exists for dropped XP in vanilla.
  - This cap is why you always seem to get 7-and-a-bit levels after death when playing vanilla.
- **Experience Kept** _(see below, server-side)_
  - Has the values '100%', '75%', '66%', '50%', '33%', '25%', and 'Vanilla'
  - Changes how the amount of experience kept on death is calculated.
    - Percentage settings simply let the player keep a percentage of their XP.
    - 'Vanilla' uses the vanilla algorithm, which gives you 7 XP points (the amount needed to go from level 0 to level 1) per level.
  - If you're editing the config file manually, the accepted values are `ALL`, `THREE_QUARTERS`, `TWO_THIRDS`, `HALF`, `ONE_THIRD`, `ONE_QUARTER`, and `VANILLA`.
- **Experience Decay** _(true/false, server-side)_
  - Enables or disables the gradual loss of stored experience as the grave decays.
  - If enabled, the original saved amount (determined by other configs such as Experience Kept) is divided by the decay stage to get the final amount (so, at Stage 1 you get 100%, Stage 2 only gives 50%, and Stage 3 is 33%).

### Misc Configs
- **Aesthetic Gravestones** _(true/false, server-side)_
  - Enables or disables Aesthetic Gravestones.
  - Requires a server restart to take effect.
- **Owner-only Access** _(true/false, server-side)_
  - Enables or disables Gravestones requiring their owner to open them.
- **Spawn Skeletons** _(true/false, server-side)_
  - Enables or disables Gravestones spawning Skeletons when their owners are nearby.
  - Skeletons have a 50/50 chance of either being equipped with a bow and a leather helmet, or just an iron helmet.
  - Skeletons do not drop XP or bones to prevent farming.
  - Skeletons die naturally over time, similarly to Vexes.
  - I really don't know why this was ever added but there's not really a reason to remove it so I guess it stays.
- **Broadcast Collection** _(true/false, server-side)_
  - Enables or disables successful collection of gravestones being sent in chat.
  - Also broadcasts the coordinates of the collected gravestone if Broadcast Coordinates is enabled.
- **Broadcast Coordinates** _(true/false, server-side)_
  - Enables or disables the coordinates of placed gravestones being sent in chat after a player dies.
- **Console Info** _(true/false, server-side)_
  - Enables or disables console being filled with very detailed information about gravestones.
  - This mostly exists for debugging, but may be useful for server owners in certain circumstances.
- **Time Format** _(see below, client-side)_
  - Changes the time format format shown on the front of the Gravestone.
  - Can be set to DD/MM/YYYY, MM/DD/YYYY, or YYYY/MM/DD.
  - Is client-side, so this can be configured per player.
  - If you're editing the config file manually, the accepted values are `DDMMYYYY`, `MMDDYYYY`, and `YYYYMMDD`