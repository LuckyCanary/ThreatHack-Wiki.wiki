# Creature Interaction Matrix

This matrix focuses on relationships that make actors behave differently because another creature, object, or environment state exists. It does not duplicate every creature stat.

## Ward ecology

| Actor | Interacts with | Implemented relationship |
|---|---|---|
| [Glyph Scarab](Glyph-Scarab) | Damaged living Ward Construct | Searches within maintenance range and performs a channeled field repair; destroyed Constructs and extracted Ward Stones stay destroyed |
| Glyph Scarab | Powered local ward network | Its field-repair fraction gains an additional bonus |
| Glyph Scarab | Ruin Delver | Can treat the Delver as an autonomous NPC combat target in close range/retaliation context |
| [Ward Construct](Ward-Construct) | Nearby Wisp/Scarab support | Knockback behavior can choose displacement that opens space around support allies |
| Ward Construct | Ward-command state | Can remain command-dormant until released/awakened by encounter state or damage |
| [Ward Wisp](Ward-Wisp) | Marked target | Can channel Ward Shock toward a marked target |
| Ward Wisp | Powered local ward network | Ward Shock is amplified: longer restraint/electrified/stun consequences |
| Ward Wisp | Terrain/line of fire | The shock channel can snap if range or projectile path is broken |

## Other actor/environment relationships

| Actor | Interacts with | Implemented relationship |
|---|---|---|
| [Water Nymph](Water-Nymph) | Water/fountain ecosystem | Water-aligned caster/support behavior; Water affinity and strong Lightning vulnerability make terrain state especially important |
| [Fire Demon](Fire-Demon) | Newly ignited oil | Can rarely emerge from an oil ignition event |
| [Ruin Delver](Ruin-Delver) | Ward actors | Treats Ward Construct, Ward Wisp, and Glyph Scarab as ward targets and can provoke ward retaliation |
| Ruin Delver | World loot | Scavenges items/equipment/consumables; death loot reflects what it is actually carrying rather than only a synthetic fixed drop |
| Fang | Glyph Scarab remains | Can forage and consume Scarab remains when not full and within its leash/forage constraints |
| Fang | Ordinary floor food/corpses | Can forage appropriate food/remains under its AI permissions |
| Fang | Player route | Guard routing can use the player's tile as transit without displacing the player |
| Fang | Charged fountain | Direct command can send Fang to approach and drink once |

See [Creature Stats](Creature-Stats), [Fang Interaction Matrix](Fang-Interaction-Matrix), and [Ward Interaction Matrix](Ward-Interaction-Matrix).
