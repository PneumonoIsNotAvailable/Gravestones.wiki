Up-to-date as of version 1.1.5

# Features

### Gravestones
- Are placed when a player dies, to store their items. You know how it works.
- If a player dies inside a block, will attempt to place itself in a nearby non-occupied location if possible.
  - Will break blocks to free a space if necessary, but will **never** overwrite unbreakable blocks.
  - In the very unlikely situation that all nearby spaces are occupied by unbreakable blocks,
  items will drop normally like in vanilla.
- Depending on configs, can decay over time or due to subsequent deaths.
- Depending on client-side configs, can have the dead player's head appear at the foot of the gravestone.

### Decay
- Very configurable: almost everything here can be disabled/changed based on [configs](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Configs).
- Gravestones have decay 3 stages: normal, chipped, and damaged (like anvils).
- Decay is shown visually through a change in the gravestone texture.
  - Normal gravestones appear fairly smooth.
  - Chipped gravestones have large cracks.
  - Damaged gravestones have large cracks and patches of moss.
- Decay can be progressed over time (default 8h per stage).
- Decay can be progressed by 1 stage per subsequent death.
- (Disabled by default) Experience points stored in graves can gradually disappear with each decay stage.

### Aesthetic Gravestones
- Craftable, non-functional versions of gravestones for building purposes.
- Crafted with stone and stone slabs.
  - Can be smelted in a furnace to get decayed variants (like cracked stone bricks in vanilla).
- Can be written on like signs, as well as dyed, "glow inked", and waxed.
- Can have player or mob heads placed at their feet.
- Can be disabled in configs.

### Commands
- More detailed information is available on the [commands](https://github.com/PneumonoIsNotAvailable/Gravestones/wiki/Commands) page.
- The mod's commands can:
  - Recover items lost on death
  - View the previous death locations of players
  - View the contents of existing gravestones

### Gravestone Skeletons
- This feature is **disabled by default**.
- When enabled, gravestones periodically spawn in skeletons while their owner is nearby.
- These skeletons die naturally if left alone for long enough, similarly to vexes.
- Gravestone skeletons also spawn equipped with a small amount of gear, as well as fire resistance.
- Gravestone skeletons do **not** spawn with bows.

### Misc
- A "gravestones collected" statistic visible in the statistics menu.