# Controls

ThreatHack supports keyboard and mouse play. The central contextual interaction is **HERE**: nearby actions are collected into one list, `Tab` cycles them, and `Space` performs the selected action.

| Key | Action |
|---|---|
| `Q W E / A D / Z S C` | Eight-direction movement/attack |
| Arrow keys / Numpad | Move or attack |
| `Shift` + direction | Face without moving |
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

## Mouse controls

ThreatHack supports mouse input alongside the keyboard rather than treating it as a separate control scheme.

- **Hovering** a relevant tile or object can surface its context through the same interaction/context card used by adjacency and standing-on interactions.
- **Left-click** is used for mouse-directed movement and contextual interaction where a valid target is available.
- **Mouse wheel** cycles the same contextual selection that `Tab` cycles, so keyboard and mouse expose the same HERE options.
- **Right-click** is intentionally left free rather than being bound to a conflicting alternate context menu.
- When different context sources compete for the card, the most recently relevant interaction can replace the previous card; combat context should not permanently block environmental interaction choices.

The goal is that hovering, standing on something, being adjacent to it, and using keyboard navigation all expose the **same underlying interaction model**, rather than separate overlapping popups.

## HERE interactions

HERE can include picking up items, opening or closing doors and chests, eating a corpse, using a fountain, descending stairs, trading, and other context-sensitive interactions. Cardinal and diagonal adjacency both count.

The **public playtest does not expose the developer debug menu**, even though development builds contain one.
