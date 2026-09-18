# Status Effects

ThreatHack uses temporary states for elemental interactions, tactical openings, buffs, and control. Equipment can reduce durations of harmful statuses; individual status immunity/resistance is separate from elemental damage resistance.

## Elemental conditions

| State | Base behavior |
|---|---|
| [Burning](Burning) | Base duration 3; 3 fire damage per tick; Waterlogged prevents the ignition and is consumed; Oiled doubles base duration and is consumed |
| [Waterlogged](Waterlogged) | Base duration 12; extinguishes Burning; modifies elemental resistance |
| [Oiled](Oiled) | Base duration 24; cannot apply while Waterlogged; increases fire vulnerability and changes the next ignition |
| [Electrified](Electrified) | Base duration 2; clears prepared ranged Aim and can be resisted/reduced |

## Tactical states

| State | Effect |
|---|---|
| **Pinned** | The next movement attempt tears free instead of moving |
| **Stunned** | Cannot act |
| **Armor Fractured** | -15 physical Armor rating; normally 3 turns |
| **Exposed** | Guard and physical Evasion disabled; next damaging physical hit deals 1.5× damage and consumes Exposed |
| **Aiming** | Prepared ranged shot state; Electrified interrupts it |
| **Guarding** | Connected melee pressure is blocked while Guard capacity remains |

## Magical/support states

[Stone Skin](Stone-Skin), Ward, Reveal, [Confused](Confused), Sickened, Weakened, Strengthened, Hallucinating, Concealed, ward-binding states, and encounter-specific effects use the same actor-state framework but have their own mechanics.

## See also

- [Elemental Resistance](Elemental-Resistance)
- [Combat](Combat)
- [Magic](Magic)
