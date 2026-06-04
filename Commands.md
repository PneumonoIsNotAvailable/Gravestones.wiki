This is up-to-date as of Version 1.3.0

# Commands
All of Gravestones' commands branch from `/gravestones`.
- `/gravestones getdata gravestone <pos>`
  - Returns the contents stored inside the gravestone at the position, as NBT data.
- `/gravestones getdata player <player>`
  - Returns the previous 3 death locations in the player's file.
  - If the player has died <3 times, non-existent deaths will be displayed as having occurred at 0,0,0.
- `/gravestones getuuid <player>`
  - Returns the UUID of the player. Useful for navigating recorded death files.
- `/gravestones deaths view <death>`
  - Returns the contents that were saved to a gravestone during a specific death, as NBT data.
  - `<death>` refers to a file location in the format `<UUID>/<time of death>.dat`.
    - This is autofilled, so manually looking at the folder is not required unless you are using console directly.
- `/gravestones deaths recover <death> <player>`
  - Gives the contents that were saved to a gravestone during a specific death to the player specified.
  - `<death>` refers to a file location in the format `<UUID>/<time of death>.dat`.
    - This is autofilled, so manually looking at the folder is not required unless you are using console directly.
  - `<player>` is optional, if not entered the contents will be given to the player executing the command.