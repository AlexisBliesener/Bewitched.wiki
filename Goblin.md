# Goblin

## Overview

- **Name**: Goblin  
- **Type**: Short range  
- **Stage Range**: 1, 2, 3  
- **Threat Level**: Low to Moderate  
- **Biome**: Prision, Caverns, Ritual labatory
- **Role**: General enemy to connect all levels 
- **Mood Board**: [Mood Board](Mood-Board) 

---

## Behavior & AI

### Core Behavior
- **Aggression Type**: Opportunistic and pack-based  
- **Attack Pattern**: Approaches quickly, stabs, then rolls away; more aggressive in groups

### Movement
- Ground, fast and evasive, rolling for sharp turns and maneuvers  
- **Speed**: High  
- **Pathfinding**: Agile pathfinding with avoidance behavior; able to dodge hazards and obstacles
- Should be moving around usually, but stops occasionally to look around and scout. Crouches slightly and looks around when stopped
- Acceleration/Deceleration: 7 / 14. Stops on a dime, accelerates quickly
- Tristan: I'm a fan of the goblin always have to run around and not jump, but if it must, then just enough to clear obstacles.
- [Reference to movement design doc page](https://docs.google.com/document/d/1I4iq6Q9GPnbZokycN7E49ykkp7Ape9I1rWeh30i7DY8/edit?tab=t.0)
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
