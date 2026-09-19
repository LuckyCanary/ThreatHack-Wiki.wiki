# Dungeon Interaction Matrix

This matrix covers **route, room, and progression dependencies**. Object-level verbs such as opening doors or drinking from fountains live on [Ground & HERE interactions](Ground-Interaction-Matrix).

## Route structure

| Structure / event | Connection | Relationship |
|---|---|---|
| Main Ruins 1–5 | Era 1 approach | Primary progression spine before the mandatory Warding route |
| Survey branch | Main 1 → Main 4 | Two-node alternate route when selected for the run |
| Pilgrim pocket | Random Main 1–4 attachment | One-node optional social/religious branch when selected |
| Treasury pocket | Random Main 1–4 attachment | One-node optional reward branch when selected |
| Warding route | Main 5 → Warding 1–3 | Mandatory logical depths 6–8 |
| Warding 1 | Landmark budget | Guaranteed Warding Chamber budget 1 |
| Warding 2 | Landmark budget | Guaranteed Warding Chamber budget 1 |
| Warding 3 | Boss approach | Era 1 terminus / Geomancer approach |
| Red Hunt | One eligible node | 35% run chance; at most one trial on Main 2–5 or Warding 1–2 |

## Discovery and room-state dependencies

| Mechanic | Depends on | Result |
|---|---|---|
| Secret door discovery | Search footprint + visibility | Hidden wall-like tile becomes a normal discovered door |
| Hidden trap discovery | Search footprint | Trap becomes known and eligible for Disarm |
| Survey reset | Survey puzzle state | Reset action appears only when reset is meaningful |
| Meditation | Correct meditation-room identity | Meditation action exists only in its supported context |
| Red Hunt | Eligible room and unused trial state | Trial-start interaction becomes available |
| Priest presence | Pilgrim branch | The branch guarantees at least one Priest when generation has valid placement space |
| Priest bodyguard | Pilgrim shrine room | Priest population logic supplies a nearby Priest Guard and shared deity alignment |
| Warding Chamber Core | Chamber progression | Local Ward Core extraction contributes to the finale network progression |

See [Branches](Branches), [Searching](Searching), [Pilgrim Branch](Pilgrim-Branch), [Warding Chamber](Warding-Chamber), and [Campaign](Campaign).
