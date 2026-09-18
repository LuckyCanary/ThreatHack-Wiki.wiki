# Combat

Combat is turn-based and uses the same scheduler for the player, Fang, and enemies. Positioning, action speed, weapon type, proficiency, openings, Guard, armor, evasion, elemental state, terrain, hunger, and temporary effects can all matter.

Magic is a combat style, but its resource and progression rules are documented separately in [[Magic|Magic]].

## Combat styles

- [[Melee-Combat|Melee Combat]]
- [[Ranged-Combat|Ranged Combat]]
- [[Magic|Magic]]
- [[Throwing|Throwing]]

## Threat and movement reactions

Ordinary melee threatens adjacent tiles. Reach weapons can threaten straight or diagonal locations two tiles away when the gap is usable. Leaving a hostile's threat with ordinary movement can provoke one disengagement reaction; entering a Reach weapon's outer threat can provoke a Reach intercept. [[Withdraw|Withdraw]] suppresses disengagement reactions at a time cost, but not Reach entry reactions.

## Openings

- **Exposed** disables Guard and physical Evasion. The next damaging physical hit consumes the opening and deals **1.5×** damage.
- **Armor Fractured** reduces physical mitigation by **15 Armor rating** and normally lasts 3 turns.
- A Guard break creates a short Exposed opening.

## Guard

Guard is deterministic capacity, not a random full-block roll. A stable Guard intercepts connected melee pressure while capacity remains. Ordinary pressure spends 1 capacity; attacks with at least 20 authored Impact spend 2. Repeated pressure delays recovery, while a pressure-free coarse world turn lets Guard recover 1 capacity. See [[Shields-and-Guard|Shields and Guard]].

## Technique training

Weapon families and spellcasting improve through meaningful use. See [[Combat-Proficiency|Combat Proficiency]].

## See also

- [[Combat-Interaction-Matrix|Combat Interaction Matrix]]
- [[Status-Effects|Status Effects]]
- [[Elements-and-Surfaces|Elements and Surfaces]]
- [[Equipment|Equipment]]
