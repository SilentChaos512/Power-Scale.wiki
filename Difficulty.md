## This page is a work in progress!

It is incomplete. Please excuse the dust.

# Local Difficulty

## Calculation

### From Parts

Normally, local difficulty is calculated based on several expressions in the config. The complete expression was divided into these parts to make the config screen more usable.

- `from_players` - Difficulty supplied by players (should be set to `"0.0"` to disable)
- `from_distance` - Difficulty based on the location in the world (should be set to `"0.0"` to disable)
- `lunar_multipliers` - Difficulty multiplier based on the phase of the moon (set to `"1.0"` to disable)
- `group_bonus` - Difficulty multiplier based on the number of players (set to `"1.0"` to disable)

**The final local difficulty calculation is `(from_players + from_distance) * lunar_multiplier * group_bonus`.**

### Override

If the separate expression parts do not suit you needs, there is also an override expression that can be used. You may only be able to edit this in the config file directly, because of the length of the default expression.

To use the override expression, set `use_override` to `true` and set your desired expression in `override_expression`. The difficulty part expressions will be ignored and the override expression will be used exclusively.