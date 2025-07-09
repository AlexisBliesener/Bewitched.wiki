---

## Art Assets

| Asset Name | Type | Description | File Path / Link | Owner | Related Card | Notes |
|--|--|--|--|--|--|--|

| G_Attack1 | Animation Clip | First Segment of the Goblin attack | /Assests/Animations/Goblin/G_Attack1.anim | Vale |  | Needs to be redone along with new model |
| G_Attack2 | Animation Clip | Second Segment of the Goblin attack | /Assests/Animations/Goblin/G_Attack2.anim | Vale |  | Needs to be redone along with new model |
| G_Windup1 | Animation Clip | Windup from neutral to the first attack | /Assests/Animations/Goblin/G_Windup1.anim | Vale |  | Needs to be redone along with new model |
| G_Windup2 | Animation Clip | Windup from first attack to second attack | /Assests/Animations/Goblin/G_Windup2.anim | Vale |  | Needs to be redone along with new model |
| G_Windup3 | Animation Clip | Windup from second attack to third attack | /Assests/Animations/Goblin/G_Windup3.anim | Vale |  | Needs to be redone along with new model |
| GoblinController | Animation Controller| Controller for handling goblin animation behavior | /Assests/Animations/Goblin/GoblinController.controller| Vale | | |
| RIG-Armature.001_G_AttackFULL| Animation Clip | Full attack animation sequence | /Assests/Animations/Goblin/RIG-Armature.001_G_AttackFULL.anim | Vale |  | Simply here for reference and testing for the full attack, not meant to be used for actual game |
| RIG-Armature.001_G_Idle| Animation Clip | Goblin Idle animation| /Assests/Animations/Goblin/RIG-Armature.001_G_Idle.anim | Vale | | Needs to be redone along with new model |
| RIG-Armature.001_G_Run| Animation Clip | Goblin running animation | /Assests/Animations/Goblin/RIG-Armature.001_G_Run.anim | Vale | | Needs to be redone along with new model |

| RIG-Armature_Idle | Animation Clip | Idle animation for Witch player | /Assests/Animations/Witch/RIG-Armature_Idle.anim | Vale | | Needs to be redone along with new model |
| RIG-Armature_Possess | Animation Clip | Animation for when using the Possession ability for the Witch | /Assests/Animations/Witch/RIG-Armature_Possess.anim | Vale | | Needs to be redone along with new model |
| RIG-Armature_Run | Animation Clip | Running animation for the Witch player | /Assests/Animations/Witch/RIG-Armature_Run.anim | Vale | | Needs to be redone along with new model |
| WitchController | Animation Controller | Controller for handling goblin animation behavior | /Assests/Animations/Witch/WitchController.controller | Vale | | |

| Goblin Materials | Material | Six current materials used for the Goblin enemy model | /Assests/Materials/Character Materials/Goblin | Vale | | Will be changed with new model |

| Witch Materials | Material | Six current materials used for the Witch player model | /Assests/Materials/Character Materials/Witch | Vale | | Will be changed with new model |

| Environmental Materials | Material | Six current materials used for various environmental models, including a skybox mat | /Assests/Materials/Environment Materials | Vale | | Some materials will be changed depending on if environmental assets change |

| goblinEnemy | 3D Model | Model for the Goblin enemy | /Assests/Models/Characters/goblinEnemy.prefab | Vale | | Rigged and animated, potential to be changed in the future |

| Witch | 3D Model | Model for the Witch player | /Assests/Models/Characters/Witch.prefab | Vale | | Temp model, rigged and animated, will be changed in the future |

| floor2x2 | 3D Model | Model for basic floor tile | /Assests/Models/Environment/Floors/floor2x2.prefab | Vale | | |
| column | 3D Model | Model for big stone pillar | /Assests/Models/Environment/column.prefab | Vale | | Will probably be changed |
| WallStone | 3D Model | Model for basic stone wall | /Assests/Models/Environment/WallStone.prefab | Vale | | Will probably be changed |
| woodenPillar | 3D Model | Model for wooden pillar | /Assests/Models/Environment/woodenPillar.prefab | Vale | | |

| BasicCharacter | FBX Import | Test character model | /Assests/Models/FBX Imports/BasicCharacter.fbx | Vale | | |


---

## Programming Assets

| Asset Name | Type | Description | File Path / Link | Owner | Related Card(s) | Notes |
|--|--|--|--|--|--|--|
| Buffs | C# Monobehavior Script | Holds the buff values the player has | Scripts/AbilityStuff/Buffs.cs | Andy |  |  |
| DashHitBox | C# Monobehavior Script | Attack area control for the Goblin dash attack | Scripts /AbilityStuff /Goblin /DashHitBox.cs | Andy |  |  |
| KnifeHitBox | C# Monobehavior Script | Attack area control for the Goblin knife attack | Scripts /AbilityStuff /Golbin /KnifeHitBox.cs | Andy |  |  |
| LanceHitBox | C# Monobehavior Script | Attack area control for the Guard lance hitbox attack | Scripts /AbilityStuff /Guard /LanceHitBox.cs | Andy |  |  |
| ShieldBashHitBox | C# Monobehavior Script | Attack area control for the Guard shield bash attack | Scripts /AbilityStuff /Guard /ShieldBashHitBox.cs | Andy |  |  |
| KnockbackOrb | C# Monobehavior Script | Applies knockback to KnockbackControl objects | Scripts /AbilityStuff /Hag /KnockbackOrb.cs | Andy |  |  |
| BasicHitBox | C# Monobehavior Script | Generalized hitbox to be used in attacks | Scripts /AbilityStuff /Miscellaneous /BasicHitBox.cs | Andy |  |  |
| HitStunSpin | C# Monobehavior Script | Spins the character around when stunned | Scripts /AbilityStuff /Miscellaneous /HitStunSpin.cs | Andy |  |  |
| KnockbackCone | C# Monobehavior Script | Applies knock back force to KnockbackControl objects | Scripts /AbilityStuff /Miscellaneous /KnockbackCone.cs | Andy |  |  |
| KnockbackControl | C# Monobehavior Script | Accepts knock back force from KnockbackCones and KnockbackOrbs and applies it to its gameobject | Scripts /AbilityStuff /Miscellaneous /KnockbackControl.cs | Andy |  |  |
| ParentHitbox | C# Monobehavior Script | Used with BasicHitbox for generalized attacks | Scripts /AbilityStuff /Miscellaneous /ParentHitbox.cs | Andy |  |  |
| PossessionOrb | C# Monobehavior Script | Moves forward and handles putting player into possessed enemy if it hits any | Scripts /AbilityStuff /Miscellaneous /PossessionOrb.cs | Andy |  |  |
| SwingPivot | C# Monobehavior Script | The pivot from where BatHitBox attacks will pivot | Scripts /AbilityStuff /Miscellaneous /SwingPivot.cs | Andy |  |  |
| BatHitbox | C# Monobehavior Script | Attack area control for the Orge Bat attack | Scripts /AbilityStuff /Orge /BatHitbox.cs | Andy |  |  |
| SlamHitbox | C# Monobehavior Script | Attack area control for the Orge Slam attack | Scripts /AbilityStuff /Orge /SlamHitbox.cs | Andy |  |  |
| Character | C# Monobehavior Script | Base class for all characters | Scripts /CharacterScripts /Character.cs | Andy |  |  |
| Hag | C# Monobehavior Script | Handles Hag specific attacks | Scripts /CharacterScripts /Hag.cs | Andy |  | Inherts from Character |
| Enemy | C# Monobehavior Script | Base class for all enemies | Scripts /CharacterScripts /Enemies /Enemy.cs | Andy |  | Inherts from Character |
| Goblin | C# Monobehavior Script | Handles Goblin specific enemy attacks | Scripts /CharacterScripts /Enemies /Goblin.cs | Andy |  | Inherts from enemy |
| Guard | C# Monobehavior Script | Handles Guard specific enemy attacks | Scripts /CharacterScripts /Enemies /Guard.cs | Andy |  | Inherts from enemy |
| Orge | C# Monobehavior Script | Handles Orge specific enemy attacks | Scripts /CharacterScripts /Enemies /Orge.cs | Andy |  | Inherts from enemy |
| CameraController | C# Monobehavior Script | Controls the camera following the player and switching to follow possessed enemies | Scripts /CharacterScripts /Controllers /CameraController.cs | Andy |  |  |
| PlayerController | C# Monobehavior Script | Controls the movement and attacks of all character objects | Scripts /CharacterScripts /Controllers /PlayerController.cs | Andy |  |  |
| Lock | C# Monobehavior Script | The lock on each door, destorys door when unlocked | Scripts /CharacterScripts /EnvironmentScripts /Lock.cs | Andy |  |  |
| LockManager | C# Monobehavior Script | Locks and unlocks doors | Scripts /CharacterScripts /EnvironmentScripts /LockManager.cs | Andy |  |  |
| StaircaseDoor | C# Monobehavior Script | Exit of the level, loads the next scene | Scripts /CharacterScripts /EnvironmentScripts /StaircaseDoor.cs | Andy |  |  |
| Torch | C# Monobehavior Script | Controls the flickering of torches | Scripts /CharacterScripts /EnvironmentScripts /Torch.cs | Andy |  |  |
| ButtonTextSizer | C# Monobehavior Script | Expands text when hovered over, used for buttons | Scripts /CharacterScripts /UI /ButtonTextSizer.cs | Andy |  |  |
| CooldownDisplay | C# Monobehavior Script | Shows count down when ablities are on cooldown | Scripts /CharacterScripts /UI /CooldownDisplay.cs | Andy |  |  |
| HealthBar | C# Monobehavior Script | Adjusts slider for both main health bar and secondary health bar | Scripts /CharacterScripts /UI /HealthBar.cs | Andy |  |  |
| MiniHealthBar | C# Monobehavior Script | Controls health bar over enemies heads | Scripts /CharacterScripts /UI /MiniHealthBar.cs | Andy |  |  |
| PauseManager | C# Monobehavior Script | Controls the pause menu and main menu UI | Scripts /CharacterScripts /UI /PauseManager.cs | Andy |  |  |

---

## Audio Assets

| Asset Name | Type | Description | File Path / Link | Owner | Related Card | Notes |
|--|--|--|--|--|--|--|
| Witch blink ability | SFX |  |  | Garrett |  |  |
| Possession orb | SFX |  |  | Garrett |  |  |
| Leaving a possessed body | SFX |  |  | Garrett |  |  |
| Witch knockback ability | SFX |  |  | Garrett |  |  |

---

## Design Assets

| Asset Name | Type | Description | File Path / Link | Owner | Related Card | Notes |
|--|--|--|--|--|--|--|
| `GameLoopDesign.md`  | Design Doc    | Core gameplay loop documentation   | `/Docs/Design/GameLoop.md`      | Designer 1  | [ClickUp Doc #Design01](https://...) | Needs team review        |
|                      |               |                                    |                                 |             |                                  |                          |

---
