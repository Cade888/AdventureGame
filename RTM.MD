# AdventureGame Requirement Traceability Matrix

The public GitHub repository was cloned on Windows. In that clone, restore and build succeeded, and the standard dotnet test command reported 98 passed and 0 failed. After adding Wooden Door, the updated source built locally, all 98 test cases passed in an in-process harness, and the door scenario passed in the game console. The six other console scenarios below were executed as separate runs.

| Requirement ID | Status | Evidence | Notes |
| --- | --- | --- | --- |
| AGB-FR-001 | Verified | `Room`, `Program.Main`, `RoomConnectionTests` | Linked dungeon rooms. |
| AGB-FR-002 | Verified | `Program.ShowRoom`, winning run | Displays descriptions and exits when lit. |
| AGB-FR-003 | Verified | `Player.TryMove`, `PlayerTests` | Cardinal movement. |
| AGB-FR-004 | Verified | `PlayerTests`, `DoorTests`, `GoblinTests` | Invalid or blocked moves explain the outcome. |
| AGB-FR-005 | Verified | `DarknessStateTests`, `GrueCommandTests` | Unlit rooms conceal contents. |
| AGB-FR-006 | Verified | `Program.Main`, `GrueCommandTests` | Defeat and safe exceptions. |
| AGB-FR-007 | Verified | `LampTests` and reactivation run | Carried and dropped active Lamps provide light. |
| AGB-FR-008 | Verified | `Room.Items`, `ItemTests`, winning run | Visible room items are listed. |
| AGB-FR-009 | Verified | `Player.TryTake`, `TakeTests` | The selected instance moves to inventory. |
| AGB-FR-010 | Verified | `InventoryCommand`, `GrueCommandTests`, inventory run | Lists held items. |
| AGB-FR-011 | Verified | `Player.TryDrop`, `TakeTests` | The carried instance returns to the room. |
| AGB-FR-012 | Verified | `UseCommand`, `ItemUseTests` | Resolves the item and optional target. |
| AGB-FR-013 | Verified | `ItemUseTests`, winning run | Lamp, Potion, and Weapon have distinct effects. |
| AGB-FR-014 | Verified | `DoorTests`, `TreasureChestTests` | Locked objects guard access. |
| AGB-FR-015 | Verified | `DoorTests`, `TreasureChestTests` | Key compatibility uses instance identity. |
| AGB-FR-016 | Verified | `IOpenable`, `OpenCommand`, winning run | OPEN works with locked doors, an unlocked door, and the chest. From Entrance, GO NORTH is blocked until OPEN WOODEN DOOR, then GO NORTH reaches Antechamber. |
| AGB-FR-017 | Verified | `InteractableTests`, `LeverTests` | INTERACT activates the Lever. |
| AGB-FR-018 | Verified | `Room.Goblins`, `GoblinTests`, winning run | Room owns and displays the Goblin. |
| AGB-FR-019 | Verified | `GoblinTests`, fatal Goblin run | The Goblin guards the Workshop exit. |
| AGB-FR-020 | Verified | `GoblinTests`, `ItemUseTests` | Wound, defeat, recovery, and removal. |
| AGB-FR-021 | Verified | `TreasureChestTests`, winning run | The chest starts locked and holding Treasure. |
| AGB-FR-022 | Verified | `TreasureChestTests`, winning run | OPEN releases Treasure for TAKE. |
| AGB-FR-023 | Verified | `Program.Main`, winning and quit-after-open runs | Carrying the designated Treasure triggers victory. |
| AGB-FR-024 | Verified | `GrueCommandTests`, Grue and Goblin runs | Fatal encounters end the session. |
| AGB-FR-025 | Verified | `Program.Main`, quit-after-open run | QUIT ends play voluntarily. |
| AGB-RULE-001 | Verified | `TakeTests`, `TreasureChestTests` | Tests check object identity across locations. |
| AGB-RULE-002 | Verified | `TakeTests`, `Player.TryTake`, `Player.TryDrop` | Transfers preserve the instance. |
| AGB-RULE-003 | Verified | `DoorTests`, `LeverTests`, `ItemUseTests`, `TreasureChestTests` | World changes persist within the session. |
| AGB-RULE-004 | Verified | `ItemUseTests`, `TreasureChestTests` | Unsupported operations receive feedback. |
| AGB-RULE-005 | Verified | `ItemUseTests`, `InteractableTests`, winning run | Shared operations dispatch to distinct behaviors. |
| AGB-NFR-001 | Verified | `Program.Main`, console runs | Prompts, feedback, and commands use text. |
| AGB-NFR-002 | Verified | `GrueCommandTests`, console runs | Displays state transitions and command feedback. |
| AGB-NFR-003 | Verified | `InputTests`, `CommandDispatchTests`, `GrueCommandTests` | Covers normalization, syntax, and unavailable targets. |
| AGB-NFR-004 | Verified | Independent console runs | Victory, quit after chest opening, Grue defeat, Goblin defeat, dark retreat, and Lamp reactivation. |
| AGB-NFR-005 | Partial | `AdventureGame.slnx`, README.MD, successful local build | The original public revision passed clone, restore, build, and standard dotnet test. Repeat the clone and launch sequence after publishing the Wooden Door update. |
| AGB-NFR-006 | Verified | `GrueCommandTests`, `GoblinTests`, console runs | Narrative follows the action and encounter. |
