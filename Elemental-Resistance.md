# Elemental Resistance

Elemental damage uses one shared resistance resolver across spells, creatures, equipment, surfaces, and other delivery systems.

## Resolution order

The current resolver combines, in order:

1. elemental immunity
2. innate resistance/vulnerability
3. equipment bonuses
4. actor-status modifiers
5. the ground surface under the actor
6. temporary/ward modifiers
7. a per-hit interaction modifier
8. final clamping

Unless immune, effective resistance is clamped between **-100%** and **+90%**. -100% means double damage; +90% leaves 10% of base damage.

## Status modifiers

| State | Fire | Lightning | Water |
|---|---:|---:|---:|
| Waterlogged | +35% resistance | **-50% resistance** | — |
| Oiled | **-50% resistance** | +10% resistance | +25% resistance |

## Surface modifiers

| Standing on | Fire | Lightning |
|---|---:|---:|
| Water | +10% resistance | -10% resistance |
| Oil | -10% resistance | +5% resistance |

Equipment can add further context-sensitive modifiers. Status application chance is resolved separately from elemental damage resistance and can have its own immunity/resistance.

## See also

- [[Elements-and-Surfaces|Elements and Surfaces]]
- [[Elemental-Interaction-Matrix|Elemental Interaction Matrix]]
- [[Status-Effects|Status Effects]]
