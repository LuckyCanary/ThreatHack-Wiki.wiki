# Fang

Fang is the player's permanent canine companion. He participates in the same broad actor systems as other living creatures—HP, attributes, hunger, statuses, movement timing, and combat progression—but has his own command and stance AI.

## Starting profile

| Stat | Value |
|---|---:|
| Max HP | **105** |
| Max Mana | **20** |
| Armor | **5** |
| Might | 3 |
| Precision | 1 |
| Vitality | 3 |
| Perception | 4 |
| Will | 1 |
| Movement time | **75%** of ordinary baseline |
| Hunger | **1500 / 1500** |
| Level cap | 20 |

Fang is immune to **Sickened**. His natural body supports Guard behavior, but the companion AI uses that defensive posture through the Guard stance rather than treating every stance as permanent Guard.

## Commands and stances

Fang has persistent **Guard** and **Hunt** behavior plus tactical **Direct Fang** and **Follow Me** commands. Guard emphasizes screening and protection; Hunt gives Fang more freedom to pursue threats. See [Fang Commands](Fang-Commands) for the command-by-command rules.

## Movement and screening

In Guard stance, Fang can route **through the player's tile as transit** to get ahead of the player without displacing them. This is the current screening/leapfrog behavior and is especially important in corridors where ordinary pathing would otherwise keep Fang behind the player.

## Hunger and foraging

Fang has his own hunger reserve and can forage permitted food/remains under his AI rules. Glyph Scarab remains have a specific Fang-foraging path. A Direct command can also send Fang to a charged fountain to approach and drink.

## See also

- [Fang Commands](Fang-Commands)
- [Fang Interaction Matrix](Fang-Interaction-Matrix)
- [Shields and Guard](Shields-and-Guard)
- [Creature Stats](Creature-Stats)
