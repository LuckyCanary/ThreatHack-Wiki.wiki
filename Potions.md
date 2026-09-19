# Potions

Most potions begin unidentified and use run-specific appearances. Every randomized potion effect must have a unique appearance available in the run; the content validation now treats appearance-pool exhaustion as an error rather than silently reusing a label.

## Current potion effects

| Potion | Effect |
|---|---|
| [Health Potion](Health-Potion) | Heals the greater of **40 HP** or **35% of Max HP**, rounded up |
| [Mana Potion](Mana-Potion) | Restores up to **20 Mana**; can also be brewed from Water + Bottled Wisp Essence |
| [Cleansing Tonic](Cleansing-Tonic) | Removes active Sickened |
| [Strength Potion](Strength-Potion) | +7 melee/ranged power for **20 turns** |
| [Weakness Potion](Weakness-Potion) | -7 melee/ranged power for **20 turns** |
| [Vitality Potion](Vitality-Potion) | Permanently **+2 Vitality** and immediately heals the Max-HP increase |
| [Tainted Water](Tainted-Water) | Applies sickness for **8 turns** unless the drinker is immune |
| [Holy Water](Holy-Water) | Moves selected carried equipment one BUC step toward Blessed |
| [Bottle of Oil](Bottle-of-Oil) | Oils equipment/arrows; drinking it causes sickness |
| [Bottle of Water](Bottle-of-Water) | Fountain use plus direct Fire/Oil cleansing on self/Fang |
| [Bottled Nymph Essence](Bottled-Nymph-Essence) | Permanently +20 Max HP and clears Waterlogged |
| [Bottled Wisp Essence](Bottled-Wisp-Essence) | Restores up to 15 Mana or serves as a Mana Potion ingredient |

Successfully drinking or pouring a player-owned potion leaves an [Empty Bottle](Empty-Bottle) when the physical bottle is exhausted. Enemy use and thrown potions do not create a recoverable player bottle.

See [Identification](Identification), [Cooking and Alchemy](Cooking-and-Alchemy), and [Item Interaction Matrix](Item-Interaction-Matrix).
