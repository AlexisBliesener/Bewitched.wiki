### Status: 
- [ ] Concept  
- [x] In development  
- [ ] Playable  
- [ ] Finalized  

---

### Description  
_What is the mechanic or system?_  

The Possession System allows the player to take control of nearly any enemy in the game world. Upon possession, the player assumes the enemy’s form, gaining its health pool, movement abilities, combat attacks, and other traits. Possession is temporary: the [health of the host enemy begins to decay immediately](Health-System). Once the host is depleted or left behind, the player returns to their base form, which also suffers from [decaying health](Health-System). This creates a dynamic gameplay loop that encourages chaining possessions for survival and adaptation.

---

### Design Intent  
_What purpose does it serve?_  

This system supports the game’s core design pillars of adaptive playstyles, strategic movement, and replayability. It allows the player to:
- React to different combat or exploration challenges by choosing the right host.
- Continuously make high-stakes decisions about when to possess or abandon an enemy.
- Explore a wide range of abilities without the need for rigid character classes.
- Embrace experimentation and improvisation as part of the core gameplay loop.

---

### Controls & Input  
_How does the player interact with it?_  
Example:  
- The player will left click firing a possession orb to any enemy to possess them. 
- Press Q to remove yourself from the enemy, returning to base form (or automatically eject when health reaches 0)
- Use normal combat controls while in enemy form.
- Short cooldown period between possessions.
---

### System Interaction  
_What other mechanics or systems does this connect to?_  
- [Health System](Health-System): Host health decays over time, player's health decays when not possessing.
- [Enemies](AI-Enemies): The player will take on the form, movement, and abilities of possessed enemies.
- [In Game Upgrade System](In-Game-Upgrades): Upgrades may affects host decay rate, possession cooldown rate, etc.
- UI: Possession cool down rate will be shown, abilities of possessed enemies will be shown.

---

### Success Criteria  
_How do we know it’s working?_  

- Possession feels intuitive, responsive, and satisfying.
- Players clearly understand the benefits and risks of possession.
- The loop of possession -> decay -> eject -> re-possession feels fluid and core to gameplay.
- Each enemy form offers a distinct, meaningful variation in playstyle.
- Players are motivated to experiment with different hosts throughout a run.
- Visual/audio feedback make understanding the point in the loop of possession the player is at easy and impactful.

---
