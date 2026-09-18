# Social Interaction Matrix

This matrix collects actor-to-player relationships that do not fit cleanly into combat, terrain, or item tables.

## Neutral actors

| Situation | Requirement / trigger | Result |
|---|---|---|
| Intentional attack on neutral | Player chooses Attack | Confirmation appears before the attack is committed |
| Neutral is provoked | Player attacks or a theft is detected | Actor becomes hostile, stops yielding/swapping peacefully, and retaliates |
| Provoked civilian is killed | Allied neutral witness within 7 tiles | A neutral allied witness can also turn hostile to the player |
| Hostile civilian at low HP | At or below 25% Max HP and still carrying gold | Surrender becomes available |
| Accept surrender | Adjacent and inventory can receive the gold | Civilian pays **all carried gold**, ends hostility, and returns to peaceful behavior |
| Decline surrender | Surrender is currently available | Offer is exhausted and combat continues |
| Break an accepted truce | Attack after accepting surrender | Hostility resumes; the Veiled Path also applies its specific Favor penalty when relevant |

## Hiring

| Actor | Conditions | Cost / duration | Result |
|---|---|---|---|
| [Pilgrim](Pilgrims) | Neutral, same deity as player, no active hired companion | 30 gold / 120 turns | Temporarily joins the player side |
| [Scavenger](Scavengers) | Neutral, same deity as player, no active hired companion | 30 gold / 120 turns | Temporarily joins the player side |
| Hired companion kill | Active hire lands the final blow | — | Player receives half the victim's normal XP, minimum 1 |

Only one finite hired companion can be active at a time. Fang is separate from this contract system.

## Theft

| Target | What can be stolen | Detection consequences |
|---|---|---|
| [Merchant](Merchants) | Shop stock | Detection provokes the merchant; unnoticed theft increases later merchant alertness |
| Neutral NPC | Carried, unequipped belongings exposed by the theft action | Detection provokes that NPC |

Stealing uses **Precision** and the trained [Stealing practical skill](Practical-Skills) to reduce detection chance. Neutral-NPC detection also responds to the target's Perception and item value.

## Priest services

| Service | Cost | Availability/result |
|---|---:|---|
| Ask covenant tenets | Free | Explains the shrine deity's conduct rules |
| Mend wounds | 10 gold | Restores HP when shrine aid is permitted |
| Renew spirit | 15 gold | Restores Mana when shrine aid is permitted |
| Altar offering | 25 gold | Grants +5 Favor when valid for the player's covenant |
| Conversion | 75 gold | Changes covenant to the priest's deity when conversion is valid |

See [NPCs](NPCs), [Faith and Altars](Faith-and-Altars), [Favor](Favor), and [Ground & HERE interactions](Ground-Interaction-Matrix).
