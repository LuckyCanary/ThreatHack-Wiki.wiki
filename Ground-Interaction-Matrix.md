# Ground & HERE Interaction Matrix

This page maps actions exposed through the canonical HERE/context system.

## Items, remains, and harvestables

| Context | Action | Result / requirement |
|---|---|---|
| Item on player's tile | Pick Up | Adds it to inventory when capacity allows; eligible materials route to Survival Kit |
| Several items on player's tile | Pick Up All | Attempts to collect the available pile |
| Edible corpse | Eat Corpse | Uses corpse-food rules |
| Bottlable special remains | Bottle Remains | Converts remains through the specific bottling interaction |
| Dungeon Fungus Cluster | Harvest Cave Fungus | Produces Cave Fungus and removes the harvested decoration |
| [Lush Pale Cave Moss](Pale-Cave-Moss) | Harvest Pale Moss | Produces Pale Moss and removes the harvested decoration |
| Kindling-bearing Root Intrusion | Gather Kindling | Produces a Kindling Bundle and removes the harvested roots |
| Exposed shallow recess | Search | Produces its one-time ordinary reward and marks the recess looted |

## Environmental transformations

| Feature | Input | Result |
|---|---|---|
| [Pale Cave Moss](Pale-Cave-Moss) | Water splash | Becomes Lush Pale Cave Moss |
| Root Intrusion | Fire | Becomes charred, or exposes a shallow recess when the roots conceal one |
| Secret-bearing ordinary boulder | Push | Moves the boulder and exposes the shallow recess underneath |

Most roots and boulders do not hide secrets. Survey puzzle boulders are explicitly excluded from the incidental-recess system.

## Fixtures and progression objects

Fountains, altars, traps, oil barrels, stairs, meditation features, Red Hunt features, Survey plinths, Ward Stones, and the Great Ward Core continue to use their existing HERE interactions.

See [HERE Interactions](HERE-Interactions), [Cooking and Alchemy](Cooking-and-Alchemy), and [Item Interaction Matrix](Item-Interaction-Matrix).
