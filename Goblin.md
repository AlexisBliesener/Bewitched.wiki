 # Goblin

## Overview

- **Name**: Goblin  
- **Type**: Short range  
- **Stage Range**: 1, 2, 3  
- **Threat Level**: Low to Moderate  
- **Biome**: Prision, Caverns, Ritual labatory
- **Role**: General enemy to connect all levels 
- **Concept Image**: [Goblin](https://cdn.discordapp.com/attachments/419963745146765322/1408173825761476648/goblin.png?ex=68a8c792&is=68a77612&hm=22df05da1eebd25b2f40644ec046b771c6d190496a38cc6e37743f8dcbfcd2aa&)
- **Mood Board**: [Mood Board](Mood-Board) 

---

## Behavior & AI

### Core Behavior
- **Aggression Type**: Opportunistic and pack-based  
- **Attack Pattern**: Approaches quickly, stabs, then rolls away; more aggressive in groups

### Movement
- **Type**: Ground, fast and evasive, rolling for sharp turns and maneuvers  
- **Speed**: High  
- **Pathfinding**: Agile pathfinding with avoidance behavior; able to dodge hazards and obstacles. Should be moving around usually, but stops occasionally to look around and scout. Crouches slightly and looks around when stopped
- The goblin should be moving around quick and agile, with small spots of pause to be able to target them. The goblin won’t be jumping around much as it’s already small and low to the ground, so it wants to use that to its advantage. It’s idle stance should be sort of hunched over, maybe bobbing side to side, always ready to dart in a different direction.
- Whenever the goblin begins to move somewhere, they should be moving quickly, and getting there fast. Speed is their strongest suit for surviving, so they shouldn’t be accelerating or decelerating slowly.
- Movement speed should be quicker than the witch, but not so fast that they’re hard to track. They should feel speedy, but not to Flash levels.
  - Movement speed: 7
  - Acceleration: 6, accelerates quickly
  - Deceleration: 14, stops on a dime
- Jumping: I don’t think the goblin will be jumping honestly, I think it would be neat if they have to always run around objects, because of how small they are. If this is too hard to do though, they should at least be able to get on top of small objects so they’re not locked in one position.

---

## Combat Stats

| Attribute         | Value  | Notes                                        |
|------------------|--------|----------------------------------------------|
| Health           |  | Fragile when isolated                        |
| Damage           |  | Quick, chip damage adds up                   |
| Armor            |  | No armor; relies on speed to survive         |
| Attack Cooldown  |  | Fast attack rate in melee                    |
| Range            |  | Short                                        |
| Speed            | 7 | High base speed; even faster during rolls    |

---

## Abilities & Attacks

### Primary: Stab
- **Type**: Short range point attack  
- **Description**: Quickly lunges forward with a dagger for a precise poke. Can chain attacks in rapid succession if not interrupted.

### Secondary: Spin
- **Type**: Close range area  
- **Description**: Performs a wild spin attack, hitting all nearby targets. Can combo with other nearby Goblins.

---

## Death Behavior

- **Death Effect**: Drops a puff of green smoke
- **Upgrade Drop Chance**: 
