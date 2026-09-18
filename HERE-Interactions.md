# HERE Interactions

**HERE** is ThreatHack's unified contextual interaction system. It collects actions available at the player's location and on nearby tiles instead of assigning a separate popup or key to every object type.

## Selection

- `Tab` cycles available HERE actions.
- `Space` performs the selected HERE action.
- The mouse wheel can cycle actions for an actionable nearby hovered tile.
- Left-click can dispatch the applicable contextual action.
- Direction labels distinguish otherwise similar nearby options.

HERE considers the tile beneath the player plus cardinal and diagonal adjacent locations. Facing helps choose the initial candidate when several locations are relevant.

## Typical actions

Depending on the situation, HERE can expose item pickup, doors, locks, chests, fountains, corpses, stairs, trading, traps, searchable furnishings, and encounter-specific interactions. Fountains can expose actions such as Drink or Dip, and an empty bottle can enable filling interactions.

The ground/item readout presents one selected entry at a time; stacked entries show a count and can be cycled rather than flooding the interface.

## Why this matters

The same underlying interaction model is used whether context came from adjacency, standing on an object, keyboard navigation, or mouse hover. This prevents a separate hover menu from disagreeing with the normal interaction card.

## See also

- [Controls](Controls)
- [Mouse Controls](Mouse-Controls)
- [Exploration](Exploration)

## Cross-system reference

See the [Ground Interaction Matrix](Ground-Interaction-Matrix) for the full object/state/action map.
