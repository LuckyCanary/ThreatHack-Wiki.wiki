# Action Timing

ThreatHack's scheduler allows different actions and actors to consume different amounts of time instead of treating every command as an identical turn.

## Movement

Ordinary movement has base action time **80**, then applies the actor's movement-time percentage. Fang, for example, has a 75% movement-time multiplier; a Ward Construct has 140%.

[[Withdraw|Withdraw]] costs the larger of normal movement +25 or 130% of normal movement.

## Representative weapon timings

| Attack | Base action time |
|---|---:|
| Hunting Knife melee | 80 |
| Pilgrim's Spear melee | 100 |
| Surveyor's Pick melee | 110 |
| Pilgrim's Hammer melee | 130 |
| Crossbow reload | 150 |

Other ordinary melee attacks use the baseline 100 unless authored otherwise.

## Representative spell timings

Spell definitions/actions may override timing. Current examples include Ignite 80, Stone Skin 120, and Fireball 140.

Action timing is why a faster actor or lighter attack can act more frequently on the shared scheduler rather than simply receiving a cosmetic speed label.

## See also

- [[Combat|Combat]]
- [[Fang|Fang]]
- [[Weapons|Weapons]]
