# Magic

Magic is one of ThreatHack's primary combat and utility systems. It is documented separately from [[Combat|Combat]] because learned spells have their own resource, preparation, mastery, targeting, and evolution rules.

## How learned magic works

1. A spellbook can permanently teach a root spell family.
2. Known spells are permanent knowledge.
3. A limited subset is **prepared** for immediate casting.
4. Learned spells spend [[Mana|Mana]].
5. Meaningful successful use and duplicate spellbooks can build mastery.
6. Some spell families branch into stronger evolved forms.

See [[Spellbooks-and-Mastery|Spellbooks and Mastery]] for progression and [[Spells|Spells]] for the current spell list.

## Active player spell families

| Spell | Base Mana | Role |
|---|---:|---|
| [[Spark|Spark]] | 5 | Lightning projectile / Electrified setup |
| [[Ignite|Ignite]] | 5 | Fire ignition and terrain interaction |
| [[Confuse|Confuse]] | 10 | Control |
| [[Water-Jet|Water Jet]] | 7 | Water damage / Waterlogged setup |
| [[Knock|Knock]] | 10 | Remote unlocking utility |
| [[Stone-Skin|Stone Skin]] | 15 | Defensive self-buff |
| [[Cure-Wounds|Cure Wounds]] | 10 | Healing |
| [[Reveal|Reveal]] | 8 | Concealment detection |
| [[Dispel|Dispel]] | 10 | Magical protection removal |

**Levitate is retired from the active learned player-spell pool in the current build.** Old definitions remain in the codebase, so older documents may still mention it.

## Magic and combat

Learned damage magic does not simply behave like a bow with different graphics. Physical openings are primarily for weapon-like attacks, while learned spell reliability is governed by casting rules and elemental effects use the elemental resolver.

## See also

- [[Combat|Combat]]
- [[Spells|Spells]]
- [[Spellbooks-and-Mastery|Spellbooks and Mastery]]
- [[Mana|Mana]]
- [[Spell-Evolution|Spell Evolution]]
- [[Elements-and-Surfaces|Elements and Surfaces]]
