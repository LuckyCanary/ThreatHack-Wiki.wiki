# Ground Interaction Matrix

This page maps the world interactions exposed through the canonical HERE/context system. Keyboard interaction, hover context, and mouse click-to-interact all ultimately resolve through the same gameplay interaction layer.

## Items and remains

| Context | Player-facing action | Requirement / result |
|---|---|---|
| Item on player's tile | Pick Up | Adds the item to inventory when possible |
| Multiple items on player's tile | Pick Up All | Attempts to collect the whole stack of ground items |
| Disguised Mimic | Open | Resolves as a Mimic bump/attack rather than a real chest |
| Ordinary edible corpse | Eat Corpse | Consumes the corpse through the corpse-food action |
| Fang's corpse | Pick Up | Fang is carried rather than eaten |
| Bottlable special remains | Bottle Remains | Uses the remains-specific bottling action |
| Glyph Scarab remains | Special remains interaction | Exposed as a distinct remains interaction; Fang can also forage these remains |
| Non-edible ordinary remains | Inspect Remains | Informational interaction rather than eating |

## Chests

| Chest state | Available interaction | Result |
|---|---|---|
| Revealed trapped chest | Disarm Chest Trap | Attempts trap disarming before access |
| Locked, ordinary chest | Unlock Locked Chest | Uses the chest unlock action |
| Locked, ordinary chest | Force Locked Chest | Alternative to unlocking |
| Key-sealed Chain cache without key | Inspect Chain Cache Seal | Explains that the Geomancer's ward-key is required |
| Closed, unlocked chest | Open Chest | Opens it, then continues into chest storage |
| Open chest | Access Chest | Opens the storage interface directly |

## Doors and passages

| World state | Available interaction | Result |
|---|---|---|
| Hidden secret door | None | It remains indistinguishable from a wall until discovered |
| Locked discovered door | Unlock Door | Attempts lockpicking/unlocking |
| Locked discovered door | Force Door | Force-based alternative |
| Locked discovered door | Kick Door | Kick-based alternative |
| Closed unlocked door | Open Door | Opens the door |
| Open door | Close Door | Closes the door |
| Collapsed passage | Rubble — Use Surveyor's Pick | Routes through the rubble-clearing movement action |

## Fountains, altars, barrels, traps

| Feature | Interaction | Result / follow-up |
|---|---|---|
| Charged fountain | Drink Water | Spends a fountain charge and resolves the fountain drink outcome table |
| Charged fountain | Dip in Water | Opens item selection; equipment uses the fountain BUC gamble, while an Empty Bottle can be filled |
| Altar | Use Altar | Opens altar rites for the altar's deity/context |
| Known active trap | Disarm Trap | Attempts trap disarming |
| Oil barrel | Fill Empty Bottle with Oil | Converts an Empty Bottle into oil if the barrel still contains oil |
| Oil barrel | Break Oil Barrel | Breaks the barrel and creates its environmental oil consequence |

## Actors

| Actor state | Context action | Result |
|---|---|---|
| Hostile living actor | Attack | Direct bump-style attack action |
| Surrendering hostile | Accept Surrender | Opens surrender confirmation/handling before the normal hostile action |
| Non-hostile living actor | Interact | Opens the universal actor interaction menu |
| Merchant | Trade / actor interaction | Merchant dialogue and trade are available through actor interaction |
| Neutral NPC with dialogue | Talk / actor interaction | Dialogue is available through actor interaction |
| Neutral or merchant target | Steal | Risky action exposed from the actor interaction menu where valid |
| Neutral target | Attack | Requires deliberate confirmation rather than becoming the safe default |

## Room and progression features

| Feature/state | Interaction | Result |
|---|---|---|
| Down stairs | Descend | Changes dungeon node/floor |
| Up stairs | Ascend | Changes dungeon node/floor |
| Searchable decoration | Search Decoration | Performs the authored decoration search |
| Meditation seat / valid brazier | Meditate | Uses Meditation in a valid meditation room |
| Eligible Red Hunt feature | Begin Red Hunt Trial | Starts the trial |
| Survey plinth when reset is valid | Reset Survey Stones | Resets the Survey puzzle state |
| Warding Chamber Ward Stone | Extract Ward Core | Extracts that node's progression Core when still available |
| Great Ward Core, inactive command | Wake Great Ward Network | Activates the command phase |
| Great Ward Core, fusion-ready | Fuse Ward Cores | Performs Core fusion |
| Great Ward Core after victory | Remove Great Ward Core | Removes the completed progression object |

## Range and mouse behavior

Some interactions require the player to **stand on the target tile**: ground items, stairs, searchable decorations, Meditation, Red Hunt, special remains, edible corpses, and remains inspection. Many object interactions instead work from an adjacent tile.

A visible distant tile can still be a click-to-interact destination. The click establishes intent first; the player paths into the required range, and the normal interaction is validated again when the action is actually performed.

See [HERE Interactions](HERE-Interactions), [Mouse Controls](Mouse-Controls), [Doors and Locks](Doors-and-Locks), and [Fountains](Fountains).
