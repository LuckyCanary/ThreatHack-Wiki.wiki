# Fang Commands

Fang combines a persistent stance with optional tactical orders.

## Guard stance

Default stance. Fang stays close, screens threats, and uses his innate Guard posture.

- leash: 4 tiles
- formation radius: 2
- no stance Power bonus
- can route across the player tile as transit for screening without swapping/displacing the player

## Hunt stance

Fang ranges farther and pursues committed targets more aggressively.

- leash: 10 tiles when Hunt aggression is available
- formation radius: 3
- +5 melee Power rating

When Hunt aggression is unavailable, its safety leash/formation behavior falls back toward Guard values.

## Direct Fang

Direct can select:

- a hostile target
- a reachable position
- a charged fountain

A fountain order tells Fang to approach and drink once; the UI can wait through Fang's scheduler turns while the order resolves.

## Follow Me

Clears the current tactical order and returns Fang to formation behavior without changing the selected persistent stance.

## See also

- [[Fang|Fang]]
- [[Fang-Interaction-Matrix|Fang Interaction Matrix]]
