### Status: 
- [ ] Concept  
- [ ] In development  
- [ ] Playable  
- [ ] Finalized  

---

### Description  
_What is the mechanic or system?_  
Familiarize the player with the mechanics they will need to use to play the game at a basic level

---

### Design Intent  
_What purpose does it serve?_  
Explain why this mechanic or system exists. What player experience or design goal does it support?

---

### Sequence of events
Open Area
- Start the player in a fairly open space they can safely move around in, and familiarize themselves with the basics of how the character controller works.
  - Current area is very short and does not give the player much space to move around in.
- *Up for discussion:* Potentially give the player one upgrade here to introduce that system

Introduce Possession
- Force the player to possess an enemy in order to progress
- Place an enemy in an unreachable position, far enough that the player needs to aim to reach them
  - Could use prison bars, or could have have some sort of gap, ledge, or cliff
  - See Tai Lung or Zaheer prison escape scenes
  - *UP FOR DISCUSSION:* Make this first enemy the guard instead of the goblins, so the player can start off feeling a little bit powerful
- Use a text prompt to show the player the aim and possession inputs
 - Maybe show possession button after the player is already aiming
- Give the player unlimited time in this possession

Introduce Combat
- After the player captures their first enemy, have them meet 2-3 more enemies in the room
- These enemies should not attack the player until they make the first move.
- Show a button prompt for the player's primary attack
- After the player uses their attack a few times, show the button prompt for secondary

Introduce Counter possession
- The first time an enemy swings at the player, slow time to a halt and force the player to use their counter-possess ability
- Text prompt should also explain the windup visual indicator, and time limit on possession
- When the player uses counter-possess, the game continues as normal.
- After the player leaves the first enemy, possession timer works as normal
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/4f7b7373-bca7-431b-8d7e-0cb69ff7ac2f" />

- Note: The camera phases are meant to be seamless enough that they do not need to be explained to the player
---

### Tech requirements: 
_What needs to be built for this to work?_  
- Text prompts
  - Explain controls, and potentially upgrades
- Semi-Passive Enemies
 - Enemies in the first room should not attack the player until the player attacks them.
- Slowdown-to-stop
 - Pause the game to explain counter possession
- Level/room layout that supports these systems

---
