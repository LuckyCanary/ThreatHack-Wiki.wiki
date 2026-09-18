# Waiting

Waiting spends turns without moving. A normal wait is available from `.` or Numpad `5`.

## Multi-turn Wait

Right-click the HUD **Wait** control to open the automatic Wait menu. The current choices are:

- **Wait 5**
- **Wait 10**
- **Wait 25**
- **Wait Until Interrupted**

Until-interrupted waiting has an internal 1,000-turn safety cap.

## Automatic interruption

Automatic waiting stops when continuing would no longer be safely passive. Interruption conditions include:

- the player or Fang taking damage or becoming incapacitated
- a visible hostile appearing
- player combat or new party damage
- a newly revealed/changed trap state
- a changed ground surface or a dangerous hazard beneath the player
- harmful conditions or Weak/Starving hunger on the player or Fang
- Fang requiring rescue/combat attention
- a pending player decision
- changing maps/floors

Any keyboard, mouse-button, or wheel input also exits the automatic waiting handler.

## See also

- [[Controls|Controls]]
- [[Hunger|Hunger]]
- [[Fang|Fang]]
