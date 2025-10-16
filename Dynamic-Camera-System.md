### Status: 
- [ ] Concept  
- [X] In development  
- [ ] Playable  
- [ ] Finalized  

---

### Description  
_What is the mechanic or system?_  
Defines how the camera moves, frames the action of the game. This helps the player navigate the game world, and hints towards what they should do

---

### Design Intent  
_What purpose does it serve?_  
Allows the player to focus on the navigation or combat at hand. While playing on controller, the player should not need to think about the camera much at all

---

### Controls & Input  
_How does the player interact with it?_  
- Works in several distinct "modes"
- can be manually moved with the mouse, resets to default y position when the character moves

**Exploration Mode**
- Default camera mode when no enemies are active
- Provides a clear view of what the player is looking at
- Over-The-shoulder view
- Rotates around to keep the character's back in view when moving left or right, allowing them to turn corners without manually moving the camera
![Roaming Camera](https://github.com/user-attachments/assets/f3afe314-d2c5-4d50-a13a-c5979ac82cea)
<img width="806" height="449" alt="exploration angle" src="https://github.com/user-attachments/assets/50bdd5d3-a5a4-4395-87c5-671623495cf8" />


**Aim Mode**
- Active while a player is aiming an attack, such as [Possession](https://github.com/AlexisBliesener/Bewitched/wiki/Possession)
- Similar or same camera angle as Exploration mode - potentially more zoomed in
- does not rotate when player moves left/right


**Combat Mode**
- Active while enemies are able to attack the player
- Zoomed-out view of a battle
- Most dynamic camera mode
Camera moves:
- When a player gets hit, center the enemy that hit them (highest priority)
- When there are no enemies next to the player, or when nothing else is affecting the camera, turn the camera towards the next important enemy
  - What enemy is important? Try: Nearest, then priority que (if that doesn't feel good).
- Rotate when moving Left or Right, same as Exploration mode.
- When a player is attacking an enemy, nudge the camera to center the enemy getting hit (lowest priority)
  - nudge more when the player is jumping towards an enemy from further away
- When the last enemy is defeated, zoom in and slow down before transitioning back to main camera.

![Combat Camera - Getting Hit](https://github.com/user-attachments/assets/d8cddea7-139a-4bce-be09-906bf97b47ee)

![Combat Camera - new enemy](https://github.com/user-attachments/assets/6f7a36c2-bafb-42fe-a668-47a56ec980b3)

<img width="806" height="449" alt="Combat camera angle" src="https://github.com/user-attachments/assets/54a847c6-37c6-458b-a792-9795636d23a0" />

---

### System Interaction  
_What other mechanics or systems does this connect to?_  
- [ ] List all systems 

[3rd Person Character Controller](https://github.com/AlexisBliesener/Bewitched/wiki/3rd-Person-Character-Controller): Used on the player controller

[AI Enemies](https://github.com/AlexisBliesener/Bewitched/wiki/AI-Enemies): Enemies may need to slightly tweak how the camera behaves
---

### Success Criteria  
_How do we know it’s working?_  
List what a "good" implementation looks like:
- Feels responsive and fluid  
- Intuitive for players to use  
- Responds to player expectations
- Player should not need to touch the Right Stick during combat

---
