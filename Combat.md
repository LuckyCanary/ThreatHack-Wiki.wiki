# Combat

Combat is turn-based and uses the same world scheduler for the player, Fang, and enemies. Positioning, weapon type, hunger, status effects, armor, elemental state, and terrain can all matter.

## Melee

Moving into a hostile actor performs a melee attack. Neutral actors require confirmation before deliberate attacks. Melee performance can improve through the visible Melee practice rank.

## Bows and arrows

Arrows can travel along cardinal or diagonal lines. Accuracy becomes worse beyond two tiles. Bows cannot be used as ordinary melee weapons and cannot be fired while a hostile is adjacent, so ranged characters need space or a quick weapon swap.

Arrows have a baseline recovery chance after impact or a miss, and Ranged efficiency improves recovery. Some equipment further improves ranged accuracy or practical firing range.

## Projectiles

Projectile attacks resolve when the visual projectile reaches its committed world tile. Hit/miss, damage, breakage, recovery, and messages happen after arrival. Enemy turns wait for a committed player projectile to finish.

## Runed Staff

The Runed Staff is a reusable magical weapon rather than a normal spell. It launches a mana-free bolt, cannot be channeled while crowded by an adjacent enemy, and must recharge between shots.
