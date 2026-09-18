# Ground & HERE Interaction Matrix

This page maps actions exposed through the canonical [HERE/context system](HERE-Interactions). Keyboard interaction, hover context, and click-to-interact resolve through the same gameplay interaction layer.

## Items and remains

| Context | Action | Result / requirement |
|---|---|---|
| Item on player's tile | Pick Up | Adds it to inventory when capacity allows |
| Several items on player's tile | Pick Up All | Attempts to collect the available pile |
| Disguised Mimic | Open | Resolves as the Mimic encounter, not a normal chest |
| Edible corpse | Eat Corpse | Uses corpse-food rules |
| Fang's corpse | Pick Up | Fang is carried rather than eaten |
| Bottlable special remains | Bottle Remains | Converts the remains through its specific bottling interaction |
| Other remains | Inspect Remains | Gives information when no edible/bottling action applies |

## Chests and doors

| State | Action | Result |
|---|---|---|
| Revealed trapped chest | Disarm Chest Trap | Attempts disarming before access |
| Locked chest | Unlock / Force | Uses the selected access method |
| Key-sealed Chain cache | Inspect Seal | Explains the required ward-key condition |
| Closed unlocked chest | Open Chest | Opens the container |
| Open chest | Access Chest | Opens storage directly |
| Hidden secret door | None | Behaves as a wall until [Searching](Searching) reveals it |
| Locked discovered door | Unlock / Force / Kick | Offers available access methods |
| Closed unlocked door | Open Door | Opens it |
| Open door | Close Door | Closes it |
| Collapsed passage | Use Surveyor's Pick | Routes through the rubble-clearing action |

## Fixtures and progression objects

| Feature | Action | Result / follow-up |
|---|---|---|
| Charged fountain | Drink Water | Spends a charge and resolves the fountain drink table |
| Charged fountain | Dip in Water | Equipment uses the fountain dip rules; an Empty Bottle can be filled |
| Altar | Use Altar | Opens deity/context-appropriate rites |
| Known active trap | Disarm Trap | Attempts trap disarming |
| Oil barrel | Fill Empty Bottle | Produces Bottle of Oil while oil remains |
| Oil barrel | Break | Creates the barrel's environmental oil consequence |
| Stairs | Ascend / Descend | Changes dungeon node/floor |
| Searchable decoration | Search Decoration | Resolves its special search interaction |
| Valid meditation feature | Meditate | Uses [Meditation](Meditation) in the supported room context |
| Eligible Red Hunt feature | Begin Trial | Starts the Red Hunt trial |
| Survey plinth | Reset Survey Stones | Appears only when the puzzle can currently be reset |
| Warding Chamber Ward Stone | Extract Ward Core | Removes that chamber's available progression Core |
| Great Ward Core | Wake / Fuse / Remove | Available action depends on finale progression state |

## Actors

Living non-hostile actors appear as a single **Interact** entry; dialogue, trade, theft, hiring, services, and deliberate attack choices are resolved inside the actor interaction flow. Hostile actors expose combat behavior, and surrendering civilians can expose **Accept Surrender**.

See [Social Interaction Matrix](Social-Interaction-Matrix) for the detailed actor relationships rather than duplicating them here.

## Range and mouse behavior

Ground items, stairs, special remains, corpses, Meditation, Red Hunt, and searchable decorations generally require occupying the relevant tile. Many doors, chests, fixtures, and actors are used from adjacency. A distant click can establish intent and path toward the target; the interaction is validated again when the player reaches a legal range.

See [HERE Interactions](HERE-Interactions) and [Mouse Controls](Mouse-Controls).
