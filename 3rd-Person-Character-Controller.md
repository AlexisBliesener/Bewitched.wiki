### Status: 
- [ ] Concept  
- [x] In development  
- [ ] Playable  
- [ ] Finalized  

---

### Description  
_What is the mechanic or system?_  

The player moves and fights using a third-person character controller, similar to the one in [Risk of Rain 2](Gameplay-References).  This controller handles player navigation, combat inputs, and abilities. A key feature is the ability to [possess enemies](Possession), which temporarily switches the player’s control to the possessed enemy using the same controller logic. The controller must be modular and flexible to support varying movement styles and abilities across different enemy types while maintaining a consistent player experience.

---

### Design Intent  
_What purpose does it serve?_  

This system provides a solid, responsive foundation for gameplay that feels fluid and empowering. It supports both core movement/combat and the game’s unique possession mechanic, allowing players to seamlessly transition between controlling their base character and any enemy they possess. The goal is to create a versatile, scalable input system that supports dynamic gameplay and encourages experimentation. It also helps maintain a unified feel across different playable entities, despite their mechanical differences.

---

### Controls & Input  

- [Movement](Player-Movement-Design): WASD, left analog stick
- [Look around](Player-Camera-Design): Mouse, right analog stick. See [Dynamic Camera System](https://github.com/AlexisBliesener/Bewitched/wiki/Dynamic-Camera-System) for details
- [Primary skill](Player-Primary-Skill): Left mouse button, Left Button on controller
- [Secondary skill](Player-Secondary-Skill): Right mouse button, Right Button on controller
- Pause screen: esc, select
- Interact: F, controller bottom button
- Aim: Left Trigger, Left shift button
- [Possess](Possession): Right trigger, R
- Leave possession/Dodge: Top button
  - If the player uses this option while possessing an enemy, they end possession and dodge in a direction chosen by the player
  - If an enemy is attacking, the player can use this ability to dodge attacks. If the player, in their base form, attempts to use this when an enemy is not attacking, the move cannot be used again for 0.3 seconds (designer tunable). If the player presses the input during this lockout window, the timer restarts. This lockout does not apply if the player successfully dodges an attack.

---

### System Interaction  
_What other mechanics or systems does this connect to?_  

- [Possession System](Possession): Control transfers to enemy body when possessing.
- [Health System](Health-System): Damage from or to player affects the health system.
- [In Game Upgrades](In-Game-Upgrades): In game upgrades effect character controller stats.
- [Rare Build Changing Upgrades](Rare-Build-Changing-Upgrades): Rare build changing upgrades add entirely new abilities to the character controller.

---

### Success Criteria  
_How do we know it’s working?_  

- Movement and combat feel responsive and intuitive.
- Transitioning between the player character and possessed enemies is smooth.
- The same controller works seamlessly across different enemy types.
- The player always feels in control, regardless of what form they are in.

---
