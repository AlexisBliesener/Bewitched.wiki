---

## Art Assets

| Asset Name | Type | Description | File Path / Link | Owner | Related Card | Notes |
|--|--|--|--|--|--|--|
| `Player_Model`  | 3D Model     | Main character mesh + rig      | `/Assets/Models/Player.fbx`     | Art Team    | [Trello #12](https://...)       | Rigged & animated        |
|                 |              |                                |                                 |             |                                  |                          |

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
