# Elements and Surfaces

ThreatHack's elemental system is shared by spells, creatures, ammunition, hazards, equipment, and terrain. It is therefore documented separately from both [[Combat|Combat]] and [[Magic|Magic]].

## Core elements and states

- [[Fire|Fire]] / [[Burning|Burning]]
- [[Water|Water]] / [[Waterlogged|Waterlogged]]
- [[Lightning|Lightning]] / [[Electrified|Electrified]]
- [[Oil|Oil]] / [[Oiled|Oiled]]

## State transformations

Waterlogged immediately extinguishes Burning. If water meets an Oiled actor, the oil is washed off and that interaction does **not** immediately replace it with Waterlogged. Fire aimed at a Waterlogged actor consumes Waterlogged instead of applying Burning. Igniting an Oiled actor consumes Oiled and doubles the base Burning duration.

Oil cannot coat an actor while Waterlogged.

## Ground surfaces

Water can extinguish ground fire and wash away oil patches. Oil does not overwrite existing water or fire. Connected oil can ignite as a pool, and adjacent active fire can spread into connected oil on a surface update. Fire striking water dries/removes the affected water tile with a steam response.

Newly ignited oil can rarely produce a [[Fire-Demon|Fire Demon]], making the environment a potential creature source rather than only a damage surface.

For exact damage modifiers, see [[Elemental-Resistance|Elemental Resistance]]. For the larger cross-system table, see [[Elemental-Interaction-Matrix|Elemental Interaction Matrix]].
