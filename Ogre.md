# Ogre

## Overview

- **Name**: Ogre  
- **Type**: Mid range  
- **Stage Range**: 1, 2  
- **Threat Level**: High  
- **Biome**: Prision, Canverns 
- **Role**: Heavy bruiser  
- **Concept Image**: [Ogre](https://drive.google.com/file/d/1mu5R3B1WfllW6vSQ2ntUecNOoHOz9Q87/view?usp=sharing)
- **Mood Board**: [Mood Board](Mood-Board)

---

## Behavior & AI

### Core Behavior
- **Aggression Type**: Territorial and relentless  
  - This big oaf doesn't move around too much, as it takes a lot of energy, but he will come after you if you step close enough. If possible, a lower detection range on this guy could be good, owing to the more 'stand your ground' type of attitude, but maybe his chase pattern is that he won't stop chasing, as he sees his next meal.
  - Big slow walk, but still covering a lot of ground since he is so big
  - Drags the club around gives an emphasis of weight
  - No jump to big and heavy
- **Attack Pattern**: Winds up attacks with slow tells, uses large swings and ranged throws to keep players at bay.
  - This attack should have a 1-2 second windup, as well as a 4 second cooldown after attacking, but do huge damage.
  - Can not change direction once locked in. 
  - Certain range he picks up a bolder and throws it (secondary attack), periodically if you stay far away
  - In close range will choose primary club attack

### Movement
- Ground, heavy and slow, winds up into everything, screen shake on steps and attacks  
- **Speed**: Slow  
- **Pathfinding**: Simple direct pathing, will push lighter enemies aside
  - Can not jump, as he is too heavy. He must find his way around objects.

---

## Combat Stats

| Attribute         | Value  | Notes                                             |
|------------------|--------|---------------------------------------------------|
| Health           |  | Tanky enemy meant to absorb hits                  |
| Damage           |  | Devastating if not dodged                         |
| Armor            |  | Slight mitigation                                 |
| Attack Cooldown  | 4 | Long windup with big payoff                       |
| Range            |  | Close with club, mid with rock throw              |
| Speed            | 2 | Very slow movement                                |

---

## Abilities & Attacks

### Primary: Club
- **Type**: Short range swing
- **Description**: Slams a massive club in a wide arc. Causes knock back. 
  - Long wind-up before hitbox is enabled, around 1-2 seconds. Allow the player to see it and react to it, but not enough to always dodge it.
  - side to side swing 

### Secondary: Throw
- **Type**: Mid range projectile  
- **Description**: Picks up a boulder and hurls it in a straight line with slight arc at the end. Crashes down for area damage on impact. Leaves behind a small debris hazard for a few seconds.
  - Debris should last around 6-7 seconds if we do end up doing this
  - bolder about the same height of the witch model, looks like it could crush you when hit
  - Half or quater amount of damage than the club
  - Straight line throw
  - Small arc at around a quater way to the player it starts to fall off
  - Range on the bolder should be more mid range, since big and heavy object, ~5 times its height, play around with this range

---

## Death Behavior

- **Death Effect**: Falls to the ground with a shockwave that knocks back nearby players and enemies. 
  - Drops to knees and drops club alongside it, before falling face first into the ground. The animation in total should take around 2-3 seconds, longer than the club swing, and deals about the same amount of damage as a club swing, if not a little less.
- **Upgrade Drop Chance**: 

## AI Flowchart
- [Ogre AI Chart](Ogre-AI-flow)
