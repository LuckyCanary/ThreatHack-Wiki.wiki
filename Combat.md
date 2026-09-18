# Combat

Combat is turn-based and uses the same world scheduler for the player, Fang, and enemies. Positioning, weapon type, openings, armor, evasion, elemental state, terrain, hunger, and status effects can all change a fight.

Magic is a combat style, but its resource and progression rules are documented separately in [[Magic|Magic]]. Environmental damage and elemental states are covered in [[Elements-and-Surfaces|Elements and Surfaces]].

## Major combat styles

- [[Melee-Combat|Melee Combat]] — close-range weapon attacks and weapon-specific traits
- [[Ranged-Combat|Ranged Combat]] — bows, crossbows, ammunition, Aim, and projectile rules
- [[Magic|Magic]] — learned spells, Mana, preparation, mastery, and casting
- [[Runed-Staff|Runed Staff]] — a reusable magical weapon that is not an ordinary learned spell

## Physical openings and combat states

ThreatHack uses visible combat states rather than a hidden universal combo meter. Examples include **Exposed**, **Armor Fractured**, **Pinned**, **Stunned**, **Guarding**, and **Aiming**. See [[Status-Effects|Status Effects]] for the full player-facing reference.

## Projectiles

Projectile attacks resolve when the projectile reaches its committed world tile. Hit/miss, damage, recovery, breakage, and messages resolve on arrival rather than at launch.

## Positioning

Distance and adjacency matter. Bows cannot be fired while a hostile is adjacent, spears are designed to control approach rather than crowded fighting, and several magical/ranged attacks also require room to channel or aim.

## Related systems

- [[Weapons|Weapons]]
- [[Equipment|Equipment]]
- [[Status-Effects|Status Effects]]
- [[Elements-and-Surfaces|Elements and Surfaces]]
- [[Progression|Progression]]
