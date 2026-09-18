# Interaction Matrix

ThreatHack is built around mechanics changing the meaning of other mechanics: status states alter elemental damage, creatures maintain ward infrastructure, items transform into other items, movement choices trigger combat reactions, and the same world object can expose several different actions.

This section is a **cross-system reference**, not a replacement for the normal articles. It is split into focused matrices so the information stays usable on GitHub instead of turning into one enormous grid.

## Matrix directory

| Matrix | Best used for |
|---|---|
| [Ground & HERE interactions](Ground-Interaction-Matrix) | What can be done to doors, chests, fountains, actors, remains, wards, stairs, traps, and other world objects |
| [Elemental interactions](Elemental-Interaction-Matrix) | Fire, Water, Lightning, Oil, statuses, surfaces, conduction, and prepared ammunition |
| [Combat interactions](Combat-Interaction-Matrix) | Threat, reactions, Withdraw, Reach, Guard, Exposed, Armor Fractured, Aim, and ranged engagement |
| [Item interactions](Item-Interaction-Matrix) | Item transformations, BUC, religion, terrain, traps, AI use, and progression roles |
| [Creature interactions](Creature-Interaction-Matrix) | Creature-to-creature and creature-to-environment behavior |
| [Fang interactions](Fang-Interaction-Matrix) | Stances, commands, routing, foraging, fountains, hunger, and Guard |
| [Ward interactions](Ward-Interaction-Matrix) | Ward Stones, Ward Cores, Scarabs, Wisps, Constructs, the Great Ward Core, and the Geomancer encounter |
| [Dungeon interactions](Dungeon-Interaction-Matrix) | Branch placement, special rooms, Red Hunt, Warding route, and secret-door/search relationships |

## How to read the matrices

**Trigger / source** is the thing that initiates the interaction. **Target / context** is the thing affected. **Result** is the implemented consequence. When a relationship depends on state, the matrix states that explicitly rather than implying it always happens.

The matrices intentionally distinguish three different kinds of relationships:

1. **Direct rules** — one mechanic immediately changes another, such as Water removing Oiled.
2. **Context rules** — the effect exists only in a particular context, such as a Ward Wisp receiving stronger Ward Shock behavior while the local ward network is powered.
3. **Transformation/progression rules** — one object or state becomes another, such as an Empty Bottle becoming Bottled Water at a fountain.

## Coverage rule

These pages describe relationships confirmed in the current source snapshot. A normal article may summarize an interaction, but the matrix is the better place for the cross-system view. Debug-only hooks and implementation bookkeeping are omitted unless they correspond to something the player can encounter.
