### Status: 
- [ ] Concept  
- [x] In development  
- [ ] Playable  
- [ ] Finalized  

---

### Description  
_What is the mechanic or system?_  

All enemies will feature unique AI behavior. Each enemy will have its own combat style that dynamically changes based on situational factors such as remaining health and nearby allies. For instance, enemies of the same type may group up for coordinated attacks, while others prefer to engage solo. Some may become aggressive when near death, attempting one final strike, while others might retreat to survive. These AI behaviors also affect how enemies act when possessed by the player, ensuring that each one feels distinct, with different movement styles and abilities.

---

### Design Intent  
_What purpose does it serve?_  

The goal of this system is to make combat encounters feel dynamic and unpredictable while giving personality and tactical depth to enemies. By designing enemies with varying behavior states, the game encourages players to observe and adapt to different enemy patterns. This also enriches the [possession mechanic](Possession), as playing as each enemy offers a fresh experience due to their unique movement, AI tendencies, and combat roles. It supports emergent gameplay and increases replayability by ensuring that no two encounters feel exactly the same.

---

### Controls & Input  
_How does the player interact with it?_  

- Combat: Players must react to how enemies behave.
- [Possession](Possession): The player can possess the enemies, the base AI is then overridden and the player takes on the enemies movement, abilities, and health.

---

### Encounters
_Climactic fights with a new enemy at the end of a level_

**Goals:**
- Test player mastery over a specific skill, enemy, or set of enemies
- Introduce a new enemy in a new and intimidating way
- Provide an exciting conclusion to every level

**Encounter format:**
- Encounter enemies are generally larger and more powerful variants of the base enemy. They cannot be possessed by the player during the main course of the fight
- Place one powerful enemy alone in a large room
  - If possible, place obstacles that make that enemy specifically harder to fight
- Give the player time to observe the encounter enemy before damage is able to be exchanged.
- Sparingly but consistently place one additional enemy type into the room, so that the player can possess them to fight the encounter enemy
 - This enemy should be one the player is familiar with, and one that is weak against the encounter enemy.
 - The mechanism for spawning in the enemy can vary from fight to fight. Goblins could be summoned by the Ogre, fed to the Serpent, or sacrificed by Dryads
 - The player should be in possession of an enemy for most of the fight, but not have constant access to them. Let the player panic as their timer gets lower.
- Once the player has dealt enough damage to the encounter enemy (1.5x-3x the base health, subject to tuning), the Encounter Enemy becomes dazed dizzy, and **vulnerable to possession**
 - Encounter stays in this state for ~5 seconds. If the player does not possess within this time, the Encounter regains 1/3 of it's previous health and begins attacking again
 - Make it VERY CLEAR to the player that the encounter is possessable during this window. Add particles, change colors, add a UI button prompt, do not let the player miss that this is an option.
- After the player successfully possesses the Encounter, one more room. Here, the player is able to mow through the enemy types it used to defeat the encounter
  - This moment is meant to be a power trip. Cheat the design of this room accordingly.
   - Give the player much more time in the encounter than they need.
   - Make the enemies in the room die in one hit
- Once the player completes this "epilogue room," let them advance to the next level.

---

### System Interaction  
_What other mechanics or systems does this connect to?_  
- [Possession](Possession): The player can possess these enemies taking over their movement, abilities, and  health.
- [3rd Person Character Controller](3rd-Person-Character-Controller): The player controller will move seamlessly into enemies to control them when possessed.
- [Health System](Health-System): Enemies will be able to hurt the player, the player becomes the enemy that is being possessed.

---

### Success Criteria  
_How do we know it’s working?_  

- Enemy behavior feels varied and adaptive rather than predictable.
- Group dynamics emerge naturally.
- Players can identify and respond to behavioral cues.
- Possessing different enemies offers meaningfully different play experiences.
- AI transitions between states are smooth and visually clear.
- Enemy actions support player decision-making without feeling unfair or overly chaotic.
- System is scalable

---
