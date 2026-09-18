# Elemental Interaction Matrix

ThreatHack's elemental system is stateful: the same hit can produce different damage or status results depending on temporary states, equipment, terrain, immunities, and the surface beneath the target.

## Actor-state interactions

| Source / state | Target / context | Implemented result |
|---|---|---|
| Water | Burning actor | Clears Burning; Waterlogged can then apply |
| Water | Oiled actor | Removes Oiled and **does not** immediately make the actor Waterlogged on that same application |
| Oil | Waterlogged actor | Oiled does not replace the existing Waterlogged state |
| Waterlogged | Incoming Fire | +35% Fire resistance |
| Waterlogged | Incoming Lightning | -50% Lightning resistance |
| Fire / Burning | Waterlogged actor | Consumes Waterlogged and prevents Burning from applying on that contact |
| Fire / Burning | Oiled actor | Consumes Oiled and doubles the base Burning duration |
| Oiled | Incoming Fire | -50% Fire resistance |
| Oiled | Incoming Water | +25% Water resistance |
| Oiled | Incoming Lightning | +10% Lightning resistance |
| Electrified | Aiming actor | Clears Aim |
| Elemental immunity | Matching elemental damage | Damage is prevented independently of whether other harmless contact rules may still apply |
| Status immunity/resistance | Matching status | Status application is checked separately from elemental damage resistance |

Default Waterlogged duration is **12 turns** and default Oiled duration is **24 turns** before equipment/status-duration modification.

## Ground and environmental interactions

| Interaction | Result |
|---|---|
| Actor standing in water | +10% Fire resistance; -10% Lightning resistance |
| Actor standing in oil | -10% Fire resistance; +5% Lightning resistance |
| Water applied to ground fire | Can extinguish the fire |
| Water applied to oil patch | Can wash away oil |
| Oil applied to water or active fire | Does not simply overwrite those surfaces |
| Fire applied to connected oil | Ignites the connected oil pool |
| Active fire beside connected oil | Can spread into the oil on a later surface update |
| Fire applied to water tile | Dries/removes affected water and produces the steam response |
| Lightning hits a target in conductive water context | Can arc through connected water to additional targets |
| Fire reaches an oil barrel | Ignites the barrel through the same elemental contact boundary |
| Newly ignited oil | Has a rare chance to produce a [Fire Demon](Fire-Demon) |

## Ammunition interactions

| Item/state | Interaction | Result |
|---|---|---|
| Arrow stack + Bottle of Oil | Prepare arrows | Oils up to **12 arrows** at once; a larger ordinary stack is split if inventory space permits |
| Oil-prepared arrows + ignition action | Ignite | Prepared arrows become burning ammunition |
| Carried oil-prepared arrows + any resolved Fire contact on carrier | Incidental ignition | The prepared arrows ignite automatically |
| Bow | Arrow selection | Uses a carried arrow stack; oil/ignition state belongs to that ammunition instance |
| Crossbow | Bolt selection | Bolts are a separate ammunition family and do not use the oil-arrow preparation path |

See [Elemental Resistance](Elemental-Resistance), [Elements and Surfaces](Elements-and-Surfaces), [Arrow](Arrow), [Bottle of Oil](Bottle-of-Oil), and [Fire Striker](Fire-Striker).
