Power Scale adds a handful of unique [EvalEx](https://github.com/ezylang/EvalEx) functions to customize certain aspects of the mod, like difficulty and scaling attributes. This wiki page covers these custom functions. See the [EvalEx documentation](https://ezylang.github.io/EvalEx/references/references.html) for more information on writing expressions in general.

# Functions used in local difficulty calculations

Local difficulty calculations are always done at a specific point, or block position, in the world. This is called the **target point**.

Although these are intended for use with difficulty calculations, they may work with scaling attributes in some cases. I have not had time to test that...

## `DEPTH_BELOW(surface_level)`

Returns how far the target point is below `surface_level`. If the target point is above `surface_level`, this function returns zero (0).

## `DISTANCE_FROM_ORIGIN()`

Returns the horizontal distance (ignoring Y-coordinate) from the origin (0, 0, 0)

## `DISTANCE_FROM_SPAWN()`

Returns the horizontal distance (ignoring Y-coordinate) from the spawn point of the world.

## `LOCAL_PLAYER_COUNT(radius)`

Returns the number of players within the given `radius`. This may be zero (0) if radius is too small.

## `LUNAR_CYCLES(phase1, phase2, ..., phase8)`

Returns different values (`phase1` through `phase8`) depending on the phase of the moon (lunar cycle). `phase1` is the full moon, `phase5` is the new moon.

## `WEIGHTED_AVERAGE_PLAYER_DIFFICULTY(radius)`

This function takes the difficulty value supplied by all players within `radius` blocks and returns a weighted average, with players closer to the center having a higher weight (and thus a bigger impact on the final value).

# Functions used in player difficulty expressions

## `ARMOR_VALUE()`

Returns the player's total armor value. Each half piece on the armor bar is 1 point, and a full armor bar is 20 points.

## `IDLE_MULTIPLIER(multiplier)`

Returns `multiplier` if the player is considered to be "idle". Returns 1.0 otherwise.

# Functions used in scaling attributes

## `REDUCED_SCALING(unscaled_value, reduction_ratio, high_value)`

If a mob's base attribute value is greater than `high_value`, the expression in `unscaled_value` will be reduced based on `reduction_ratio`. Specifically, this function returns `unscaled_value * base_value / (high_value + reduction_ratio * (base_value - high_value))` (assuming `base_value > high_value`).

