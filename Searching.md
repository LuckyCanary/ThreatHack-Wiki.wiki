# Searching

Search inspects a deterministic visible footprint for hidden features. It is not a repeated random roll on every tile.

## Radius

Base search radius is 3. Effective [[Perception|Perception]] modifies it according to:

`radius = clamp(3 + Perception - 2, 2, 6)`

Only tiles the actor has line of sight to are searched.

## What Search can reveal

- [[Secret-Doors|secret doors]], which become ordinary closed doors when found
- hidden floor traps
- traps on chests

The exact searched footprint is briefly highlighted. The map remembers searched tiles; attempting to Search when the entire current footprint has already been thoroughly searched is refused instead of encouraging repetitive searching.

Search itself produces **Quiet** noise (base radius 4), so nearby listeners can still respond.

## See also

- [[Exploration|Exploration]]
- [[Perception|Perception]]
- [[Noise|Noise]]
- [[Traps|Traps]]
