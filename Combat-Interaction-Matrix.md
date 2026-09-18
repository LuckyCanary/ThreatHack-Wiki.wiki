# Combat Interaction Matrix

## Movement, threat, and reactions

| Source / condition | Interaction | Result |
|---|---|---|
| Ordinary movement | Leaves hostile threat | Up to one ready hostile can make a disengagement reaction |
| [Withdraw](Withdraw) | Leaves hostile threat | Suppresses disengagement reactions, but movement takes longer |
| Reach weapon | Actor enters outer Reach threat | Can make a Reach intercept; Withdraw does **not** suppress Reach-entry reactions |
| Stunned / sleeping actor | Spatial reaction | Cannot spend a reaction |
| Reaction already spent | Another valid reaction trigger | No second reaction until readiness returns |

## Guard and openings

| Source / condition | Interaction | Result |
|---|---|---|
| Guard | Connected melee hit | Blocks while Guard capacity remains and spends pressure |
| Heavy Impact at 20+ rating | Guard | Spends 2 Guard capacity instead of 1 |
| Repeated connected pressure | Guard recovery | Delays the next recovery pulse |
| Pressure-free world pulse | Guard | Recovers 1 capacity |
| Guard reaches 0 | Defender | Guard break creates Exposed |
| Exposed | Guard / physical Evasion | Both are disabled |
| Exposed | Next damaging physical hit | 1.5× damage; Exposed is consumed |
| Armor Fractured | Physical mitigation | -15 Armor rating, normally for 3 turns |

## Ranged and aiming

| Source / condition | Interaction | Result |
|---|---|---|
| Electrified | Aim | Clears Aim |
| Bow | Adjacent hostile | Cannot fire while engaged at close range |
| Crossbow | Shot cycle | Loaded → fire → unloaded → reload → loaded |
| Crossbow reload | Action timing | Reload is a committed 150-time action |
| Friendly actor in projectile context | Ranged targeting | Friendly-fire rules still apply rather than treating allies as transparent |

## Weapon/system examples

| Tool / state | Cross-system role |
|---|---|
| Surveyor's Pick | Combat weapon plus terrain/trap utility |
| Geomancer's Staff | Weapon plus single-target Ward Shock control |
| Oiled / Waterlogged | Changes elemental vulnerability during otherwise ordinary combat |
| Fang Guard stance | Companion positioning plus the Guard system |

See [Combat](Combat), [Shields and Guard](Shields-and-Guard), [Ranged Combat](Ranged-Combat), [Action Timing](Action-Timing), and [Elemental Interaction Matrix](Elemental-Interaction-Matrix).
