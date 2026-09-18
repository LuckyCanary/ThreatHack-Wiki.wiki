# Fang

**Fang** is the player's canine companion. He acts through the same turn scheduler as other actors, has his own health, hunger, progression, and tactical AI, and can reach **level 20**.

## Tactics

Press `T` to open Fang tactics.

- **Guard** keeps Fang close, protects the player and himself, and tries to screen threats.
- **Hunt** uses wider formation, combat, and scent ranges and persistently pursues a selected threat while Fang is sufficiently fed.
- **Direct Fang** can assign a hostile target, an explored walkable rally tile, or a charged fountain.
- **Follow Me** clears the tactical order.

### Guard screen leapfrog

Current Guard behavior includes a limited screen maneuver: when Fang is directly behind the player relative to the travel or threat direction, he can **cross the player's occupied tile and land on the safe tile directly ahead**. This is not a swap: the player is never displaced. The move is Guard-only, safety-checked, and cooldown-limited.

## Hunger

Fang is more forgiving to feed than the player and receives the full listed nutrition of corpses. He generally leaves fresh safe corpses for the player unless his nourishment becomes low, then emergency-forages according to his safety rules.

Fang refuses rotten or inedible flesh and normally avoids poisonous corpses until hunger becomes severe. Toxic flesh can still poison him.

## Bone piles

When safe, Fang may investigate bone piles. Chewing them can temporarily improve his performance against skeletons and slow his hunger loss; occasionally he may bury a pile, delaying its later reanimation at a cost.
