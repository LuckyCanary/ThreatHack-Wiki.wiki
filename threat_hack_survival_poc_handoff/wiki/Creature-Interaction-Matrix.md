# Creature Interaction Matrix

This matrix focuses on actor ecology and environment behavior. The dense Ward-maintenance network is summarized here and documented in detail on [Ward Interaction Matrix](Ward-Interaction-Matrix).

| Actor | Interacts with | Result |
|---|---|---|
| [Glyph Scarab](Glyph-Scarab) | Damaged living [Ward Construct](Ward-Construct) | Can channel repairs; destroyed Constructs are not resurrected by this maintenance path |
| [Ward Wisp](Ward-Wisp) | Marked actor | Can channel Ward Shock; powered local ward infrastructure strengthens the result |
| [Ward Construct](Ward-Construct) | Nearby Wisp/Scarab support | Can use knockback/spacing behavior to protect support creatures |
| [Ruin Delver](Ruin-Delver) | Ward creatures | Can target them and provoke reciprocal ward hostility |
| Ruin Delver | World loot | Scavenges usable items; death loot reflects what it actually carries |
| [Water Nymph](Water-Nymph) | Water/fountain environment | Water affinity and severe Lightning vulnerability make terrain state tactically important |
| [Fire Demon](Fire-Demon) | Newly ignited oil | Can rarely emerge from an oil ignition event |
| [Fang](Fang) | Glyph Scarab remains | Can forage them under Fang's hunger/leash rules |
| Fang | Other permitted food/remains | Can forage under companion AI permissions |
| Fang | Player route | Guard routing may use the player's tile as transit without displacement |
| Fang | Charged fountain | A Direct command can send Fang to approach and drink once |
| [Priest Guard](Priest-Guard) | Priest/shrine | Spawned as a bodyguard and shares the shrine deity alignment |
| Civilian NPC | Dungeon monsters | Civilian actors treat monster factions as threats without becoming hostile to the player by default |

See [Creature Stats](Creature-Stats), [Social Interaction Matrix](Social-Interaction-Matrix), [Fang Interaction Matrix](Fang-Interaction-Matrix), and [Ward Interaction Matrix](Ward-Interaction-Matrix).
