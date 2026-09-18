# Elemental Interaction Matrix

## Actor states

| Source / state | Target / context | Implemented result |
|---|---|---|
| Water | Burning actor | Burning is cleared; Waterlogged can then apply |
| Water | Oiled actor | Oiled is removed; this interaction does not immediately apply Waterlogged |
| Waterlogged | incoming Fire | +35% Fire resistance |
| Waterlogged | incoming Lightning | -50% Lightning resistance |
| Fire / Burning | Waterlogged actor | Waterlogged is consumed and Burning does not apply |
| Fire / Burning | Oiled actor | Oiled is consumed and base Burning duration doubles |
| Oiled | incoming Fire | -50% Fire resistance |
| Oiled | incoming Water | +25% Water resistance |
| Oiled | incoming Lightning | +10% Lightning resistance |
| Electrified | Aiming actor | Aim is cleared |

## Ground surfaces

| Interaction | Result |
|---|---|
| Actor standing in water | +10% Fire resistance; -10% Lightning resistance |
| Actor standing in oil | -10% Fire resistance; +5% Lightning resistance |
| Water applied to ground fire | Can extinguish the fire |
| Water applied to oil patch | Can wash away oil |
| Oil applied to water/fire | Oil does not overwrite those surfaces |
| Fire applied to connected oil | Connected oil can ignite as a pool |
| Active fire adjacent to connected oil | Can spread into the oil on a surface update |
| Fire applied to water tile | Dries/removes affected water with a steam response |
| Newly ignited oil | Can rarely produce a [Fire Demon](Fire-Demon) |

See [[Elemental-Resistance|Elemental Resistance]] for the complete resistance-resolution order.
