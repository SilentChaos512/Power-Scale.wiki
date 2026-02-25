This page (and commands) are currently a work in progress. Please excuse the mess! :)

# Attributes

Used to get/set scaling attribute modifiers

- `ps_attributes <target> <attribute> ...`
  - `get`
    - Displays the current modifier value on `target` for the given `attribute`
  - `set <amount>`
    - Replaces the current modifier with `amount`

# Difficulty

Used to get/set difficulty on players and mobs

- `ps_difficulty`
  - `get <entity>`
    - Gets the difficulty value of the given entity (includes mobs and players)
  - `get local`
    - Gets the calculated difficulty at your current location
  - `set <entities> <value>`
    - Sets the difficulty value of all the given entities to the given value
  - `add <entities> <value>`
    - Adds the given value to the difficulty of all the given entities
    - To subtract difficulty, use a negative value
  - `reset <entities>`
    - Resets the difficulty of all the given entities to their normal starting value (typically zero)

# Player Data

Used to view a player information report

- `ps_player info <players>`
  - Displays multiple properties for the given player(s) including the player's difficulty and local difficulty at the player's location