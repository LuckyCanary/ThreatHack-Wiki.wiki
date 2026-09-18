# Controls

ThreatHack supports keyboard and mouse play. The central contextual interaction is **HERE**: nearby actions are collected into one contextual selection, `Tab` cycles them, and `Space` performs the selected action.

| Input | Action |
|---|---|
| `Q W E / A D / Z S C` | Eight-direction movement/attack |
| Arrow keys / Numpad | Move or attack |
| `Shift` + direction | Face without moving |
| `Ctrl` + direction | [Withdraw](Withdraw) one tile |
| `.` / Numpad `5` | Wait one turn |
| `Space` | Use selected HERE action |
| `Tab` | Cycle HERE actions |
| `I` | Inventory |
| `1–5` | Cast a prepared spell slot |
| `R` | Quick-swap weapon set |
| `Shift+R` | Camp |
| `F` | Fire or reload equipped ranged weapon |
| `G` | Magic menu |
| `X` | Search / Examine |
| `L` | Look around |
| `U` | Character / training / skills |
| `T` | Fang tactics |
| `J` | Journal / objectives |
| `K` | Focus utility strip |
| `M` | Toggle minimap |
| `V` | Message history |
| `?` or `H` | Controls help |
| `Esc` | Game menu |

## Mouse

- Hovering a relevant map tile updates inspection/context information.
- Left-click handles map movement or the applicable contextual action.
- `Ctrl` + left-click on a valid adjacent movement tile uses [[Withdraw|Withdraw]].
- The mouse wheel over an actionable nearby tile cycles that tile's context action, paralleling `Tab`.
- Right-click on the world map is deliberately reserved/unbound.
- Right-click is still used as **cancel/back** in menus and targeting, and right-clicking the HUD **Wait** control opens the [[Waiting|multi-turn Wait]] menu.
- HUD quick-swap and prepared-spell controls are clickable.

## HERE

HERE includes interactions from underfoot and nearby cardinal/diagonal tiles. Facing helps choose the initial target when several nearby locations compete, but it does not replace the underlying context list. See [[HERE-Interactions|HERE Interactions]].

The public playtest does not expose the developer debug menu.
