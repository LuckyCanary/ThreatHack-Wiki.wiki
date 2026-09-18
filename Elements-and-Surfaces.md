# Elements and Surfaces

ThreatHack's elemental system is shared by spells, creatures, ammunition, hazards, and terrain. It is therefore documented separately from both [[Combat]] and [[Magic]].

## Core elements

- [[Fire]]
- [[Water]]
- [[Lightning]]
- [[Oil]]

## Core actor states

- [[Burning]]
- [[Waterlogged]]
- [[Oiled]]
- [[Electrified]]

## Important interactions

| Interaction | Result |
|---|---|
| Fire + Oil | Ignites oil and can create burning ground |
| Water + Oil | Water washes oil away |
| Water + Burning | Water can extinguish Burning |
| Lightning + Waterlogged target | Waterlogged increases electrical vulnerability |
| Oiled + ignition | The resulting Burning lasts longer |

Water and oil can exist as ground surfaces. Fire can propagate through connected oil into temporary burning surfaces. The same elemental resolver is used across different delivery systems, so the environment matters even when an effect did not originate from a learned spell.

## See also

- [[Combat]]
- [[Magic]]
- [[Status Effects]]
