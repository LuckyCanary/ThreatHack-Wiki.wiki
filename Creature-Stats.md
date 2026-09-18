# Creature Stats

This page lists **runtime-derived baseline stats** for the creatures currently relevant to Era 1. These are not raw constructor numbers: HP includes Vitality, innate combat values are converted to the same rating units shown by the game UI, and starting equipment is included where it affects a creature's baseline.

| Creature | Max HP | Armor | Evasion | Move time | XP | Notable defenses |
|---|---:|---:|---:|---:|---:|---|
| [Ward Wisp](Ward-Wisp) | 45 | 0 | 20% | 70% | 15 | Lightning 80%; Electrified immune |
| [Glyph Scarab](Glyph-Scarab) | 45 | 5 | 5% | 85% | 22 | Fire 25%; Lightning 20%; Burning/Electrified status resistance 25% |
| [Water Nymph](Water-Nymph) | 110 | 0 | 0% | 90% | 85 | Water immune; Fire 50%; Lightning -100%; Burning status resistance 50% |
| [Fire Demon](Fire-Demon) | 49 | 0 | 18% | 80% | 32 | Fire immune; Water -50%; Burning immune |
| [Ward Construct](Ward-Construct) | 85 | 10 | 0% | 140% | 45 | Fire 35%; Lightning 40%; Burning/Electrified status resistance 20%; innate Guard |
| [Ruin Delver](Ruin-Delver) | 80 | 3 | 12% | 100% | 25 | Starts with Padded Tunic; no innate elemental resistance |
| [Geomancer](Geomancer) | 280 | 5 | 0% | 100% | 250 | Boss encounter mechanics provide additional protection/invulnerability windows |

Movement time uses the normal actor action-time baseline: below 100% is faster and above 100% is slower.

## Why these numbers differ from older wiki versions

Creature definitions store a **Body HP** component rather than final maximum HP. At runtime the game calculates:

`Max HP = Body HP + (Vitality × 25)`

Likewise, compact authored innate Armor, Magic Resistance, Stability, and similar combat values are converted into canonical combat-rating units before being displayed or resolved. The table therefore uses the values a live actor begins with rather than copying raw constructor arguments.

## Detailed baseline ratings

| Creature | Body HP | Vitality | Max Mana | Impact | Stability | Magic Resist | Resolve | Attributes (M/P/V/Per/W) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| [Ward Wisp](Ward-Wisp) | 20 | 1 | 80 | 5 | 5 | 20 | 20 | 1/3/1/3/4 |
| [Glyph Scarab](Glyph-Scarab) | 20 | 1 | 40 | 5 | 5 | 0 | 10 | 1/2/1/3/2 |
| [Water Nymph](Water-Nymph) | 60 | 2 | 80 | 5 | 5 | 0 | 20 | 1/1/2/3/4 |
| [Fire Demon](Fire-Demon) | 24 | 1 | 60 | 5 | 5 | 5 | 15 | 1/3/1/3/3 |
| [Ward Construct](Ward-Construct) | 10 | 3 | 40 | 15 | 30 | 10 | 20 | 3/1/3/2/2 |
| [Ruin Delver](Ruin-Delver) | 30 | 2 | 20 | 10 | 10 | 0 | 5 | 2/2/2/4/1 |
| [Geomancer](Geomancer) | 180 | 4 | 80 | 5 | 5 | 0 | 20 | 1/3/4/4/4 |

These are **unmodified starting/prototype values**. Equipment changes, statuses, ward-network effects, encounter phases, temporary bonuses, and AI-specific mechanics can change the effective values during play.

See [Creatures](Creatures) for behavior summaries and [Creature Interaction Matrix](Creature-Interaction-Matrix) for cross-system relationships.
