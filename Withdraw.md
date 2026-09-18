# Withdraw

**Withdraw** is the deliberate safe-retreat movement command used to leave melee threat without provoking an ordinary disengagement reaction.

## Controls

- Hold `Ctrl` while pressing a movement direction.
- Or use `Ctrl` + left-click on a valid adjacent movement tile.

## Cost

Withdraw is slower than a normal movement step. Its scheduler cost is the larger of:

- normal movement time + 25, or
- 130% of normal movement time.

## What it prevents

Ordinary movement that leaves an enemy's threatened area can allow **one** ready hostile to make a disengagement reaction attack. Withdraw suppresses those disengagement reactions for the step.

Withdraw does **not** suppress a separate **Reach intercept** caused by entering the outer threatened area of an enemy using a Reach weapon. Reach reactions and disengagement reactions are intentionally different rules.

Each actor has at most one spatial reaction per readiness cycle, and stunned or sleeping actors cannot use that reaction.

When Withdraw actually bypasses a live disengagement reaction, the game reports that the careful retreat took longer than a normal step.

## See also

- [[Combat|Combat]]
- [[Melee-Combat|Melee Combat]]
- [[Combat-Interaction-Matrix|Combat Interaction Matrix]]
