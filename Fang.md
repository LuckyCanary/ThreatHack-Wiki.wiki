# Fang

Fang is the player's canine companion. He uses the same world scheduler as other actors, gains experience and levels, has his own hunger, and can be directed through persistent stances and temporary commands.

## Starting profile

| Property | Value |
|---|---:|
| Base body HP | 30 |
| Innate armor | 1 |
| Might | 3 |
| Precision | 1 |
| Vitality | 3 |
| Perception | 4 |
| Will | 1 |
| Hunger | 1500 / 1500 |
| Maximum level | 20 |
| Movement-time multiplier | 75% |

Fang has innate Guard and is immune to sickness.

## Tactics

Press **T** to open Fang tactics.

**Guard** keeps Fang close, emphasizes defending the player, and screens threats. The current implementation includes a **Guard-only screening leapfrog**: in appropriate corridor/formation situations Fang can cross the player's tile to a safe landing ahead **without displacing the player**. It still consumes Fang's normal scheduled movement, has safety checks, and is not used as a general food/pathing shortcut.

**Hunt** allows wider formation, scenting, and persistent pursuit while Fang is healthy and well fed. Weakness, starvation risk, being badly hurt, or being surrounded can pull either stance back toward survival behavior.

## Commands

- **Direct Fang** — select a hostile target, explored walkable rally tile, or charged fountain.
- **Follow Me** — clear the current tactical order and return to normal stance behavior.

Direct orders and genuine survival needs can temporarily override the stance.

## Food and foraging

Fang prefers safe corpses and leaves fresh safe corpses for the player unless his own nourishment falls below 150. He receives full corpse nutrition; the player receives 85% of a corpse's listed nutrition. Fang can eventually risk poisonous corpses in an emergency and takes normal poison damage from them.

## Bone piles

When safe, Fang can investigate an unexamined bone pile within his leash. Chewing grants 30 turns of +50% damage against skeletons and slows hunger loss by 75%. There is a 15% chance he buries the bones; buried remains rise later on the ascent but return stronger.

## Death and resurrection

Fang's corpse remains marked on the explored map until collected. An altar can resurrect Fang for **10% of the player's current maximum HP (minimum 5)** plus **20 Favor**, provided his remains are carried or adjacent to the altar.

## Progression

Fang uses the same level curve and **level-20 cap** as the player. He receives autonomous versions of the player's passive growth package and automatic attribute choices when attribute growth is due.

## See also

- [[Hunger|Hunger]]
- [[Faith-and-Altars|Faith and Altars]]
- [[Combat|Combat]]
- [[Friendly-Fire|Friendly Fire]]
