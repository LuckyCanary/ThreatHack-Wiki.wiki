# Item Interaction Matrix

The source keeps a machine-readable interaction profile for the item catalog. It tracks whether an item is usable, throwable, equippable, BUC-aware, elemental, terrain-interactive, AI-usable, merchant-relevant, transformable, religion-related, trap-related, or build-progression-related.

Rather than reproducing a huge all-items × all-capabilities grid here, this page focuses on the items whose cross-system behavior is most useful to know while playing.

## Transformations and state changes

| Source item | Target / context | Result |
|---|---|---|
| Empty Bottle | Charged fountain | Becomes [Bottle of Water](Bottle-of-Water) |
| Empty Bottle | Oil barrel with oil remaining | Becomes [Bottle of Oil](Bottle-of-Oil) |
| Bottle of Water | Altar blessing rite | Becomes [Holy Water](Holy-Water) when the rite succeeds/is available |
| Bottle of Oil | Arrow stack | Prepares up to 12 arrows with oil |
| Prepared arrows | Fire Striker / valid ignition | Become ignited arrows |
| Prepared arrows carried by an actor | Actor receives Fire contact | Ignite incidentally |
| Ward Core / Cracked Ward Core | Warding progression | Routed through the Ward Core progression tracker rather than ordinary Chain-component handling |

## Equipment and BUC interactions

| Item/context | Interaction | Result |
|---|---|---|
| Any equippable item | BUC system | Equippable items participate in Blessed/Uncursed/Cursed state |
| Equippable item | Fountain dip | Can be cursed, shifted toward blessed, identified by direct experience, or trigger the rare hostile-water outcome |
| Equippable item | Holy Water | Advances one BUC step toward Blessed |
| Equippable item | Altar blessing rite | Can advance one BUC step toward Blessed for Favor |
| Equipped gear | Bottle of Oil | Oils the wearer/gear context and can apply Oiled to the actor |
| Stowed equippable gear | Bottle of Oil | Item is slicked narratively but the actor is not immediately exposed to flame through equipped state |

## Special cross-system items

| Item | Elemental | Terrain | Religion | Traps | Other notable interaction |
|---|:---:|:---:|:---:|:---:|---|
| [Bottle of Water](Bottle-of-Water) | ✓ | ✓ | ✓ |  | Reuses fountain drink/dip outcome tables; can be offered to Fang |
| [Holy Water](Holy-Water) |  |  | ✓ |  | Purifies carried equipment one BUC step |
| [Bottle of Oil](Bottle-of-Oil) | ✓ | ✓ |  |  | Oil surfaces, Oiled state, equipment oiling, arrow preparation |
| [Fire Striker](Fire-Striker) | ✓ | ✓ |  |  | Ignition tool for valid fire targets |
| [Bottled Wisp Essence](Bottled-Wisp-Essence) | ✓ |  |  |  | Ward-creature remains resource; restores Mana |
| [Bottled Nymph Essence](Bottled-Nymph-Essence) | ✓ |  |  |  | Permanent max-HP reward and clears Waterlogged |
| [Charged Ward Core](Charged-Ward-Core) | ✓ |  |  |  | Warding progression/resource |
| [Cracked Ward Core](Cracked-Ward-Core) | ✓ |  |  |  | Warding progression/resource |
| [Surveyor's Pick](Surveyors-Pick) |  | ✓ |  | ✓ | Rubble/construct/trap utility as well as melee use |
| [Lockpick](Lockpick) |  |  |  | ✓ | Door/chest lock utility |
| [Geomancer's Staff](Geomancers-Staff) |  | ✓ |  |  | Grants Ward Shock; is also a campaign-gated capstone item |

## Shared AI-use rule

Usable **Potions, Scrolls, and Food** are AI-usable under the shared item policy where the actor has permission/capability to use them. That is why an item can matter to enemy behavior even if its article is written primarily from the player's point of view.

**Later-development note:** Everfull Quiver exists in the broader project and is tagged for transformation/build progression, but it is not normal current Era 1 demo loot.
