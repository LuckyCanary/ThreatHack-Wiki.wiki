# Mouse Controls

Mouse play shares the same world actions and [[HERE-Interactions|HERE/context system]] as keyboard play.

## World map

- **Hover:** updates inspection and contextual information for the hovered location.
- **Left-click:** issues an appropriate map movement or interaction command.
- **Ctrl + left-click:** when aimed at a valid adjacent movement tile, performs [[Withdraw|Withdraw]].
- **Mouse wheel:** when used over an actionable nearby tile, cycles that tile's available contextual action.
- **Right-click:** intentionally has no ordinary world-map action assigned.

## Menus and HUD

Right-click is not globally unused. It functions as cancel/back in applicable menus or targeting handlers. On the HUD, right-clicking **Wait** opens the [[Waiting|multi-turn Wait]] menu. Tactical quick-swap and prepared-spell HUD slots can also be clicked.

## Context priority

Hovering, standing on something, adjacency, and keyboard selection feed the same context-card model rather than separate competing interaction popups. A newly relevant interaction can replace older combat/context information so combat does not permanently hide usable environmental actions.

## See also

- [[Controls|Controls]]
- [[HERE-Interactions|HERE Interactions]]
- [[Withdraw|Withdraw]]
- [[Waiting|Waiting]]
