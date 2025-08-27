# Ogre

## Overview

- **Name**: Ogre  
- **Type**: Mid range  
- **Stage Range**: 1, 2  
- **Threat Level**: High  
- **Biome**: Prision, Canverns 
- **Role**: Heavy bruiser  
- **Concept Image**: [Ogre](https://cdn.discordapp.com/attachments/419963745146765322/1408173824247070801/ogre.png?ex=68a8c792&is=68a77612&hm=ccfb4409661842e59256fd2d9272c4055f2d0f3cb61b78c9ccb1d645acb29d14&)
- **Mood Board**: [Mood Board](Mood-Board)

---

## Behavior & AI

### Core Behavior
- **Aggression Type**: Territorial and relentless  
  - This big oaf doesn't move around too much, as it takes a lot of energy, but he will come after you if you step close enough. If possible, a lower detection range on this guy could be good, owing to the more 'stand your ground' type of attitude, but maybe his chase pattern is that he won't stop chasing, as he sees his next meal.
- **Attack Pattern**: Winds up attacks with slow tells, uses large swings and ranged throws to keep players at bay. Occasionally charges if player is at distance for too long.
  - This attack should have a 1-2 second windup, as well as a 4 second cooldown after attacking, but do huge damage. 

### Movement
- Ground, heavy and slow, winds up into everything, screen shake on steps and attacks  
- **Speed**: Slow  
- **Pathfinding**: Simple direct pathing, will push lighter enemies aside
  - Can not jump, as he is too heavy. He must find his way around objects.

---

## Combat Stats

| Attribute         | Value  | Notes                                             |
|------------------|--------|---------------------------------------------------|
| Health           | 20 | Tanky enemy meant to absorb hits                  |
| Damage           | 10 | Devastating if not dodged                         |
| Armor            | 1 | Slight mitigation                                 |
| Attack Cooldown  | 4 | Long windup with big payoff                       |
| Range            | 2/10 | Close with club, mid with rock throw              |
| Speed            | 2 | Very slow movement                                |

---

## Abilities & Attacks

### Primary: Club
- **Type**: Short range swing
- **Description**: Slams a massive club in a wide arc. Causes screen shake and knock back. 
  - Long wind-up before hitbox is enabled, around 1-2 seconds. Allow the player to see it and react to it, but not enough to always dodge it.

### Secondary: Throw
- **Type**: Mid range projectile  
- **Description**: Picks up a boulder or large object and hurls it in a low arc. Crashes down for area damage on impact. Leaves behind a small debris hazard for a few seconds.
  - Debris should last around 6-7 seconds if we do end up doing this

---

## Death Behavior

- **Death Effect**: Falls to the ground with a shockwave that knocks back nearby players and enemies. 
  - Drops to knees and drops club alongside it, before falling face first into the ground. The animation in total should take around 2-3 seconds, longer than the club swing, and deals about the same amount of damage as a club swing, if not a little less.
- **Upgrade Drop Chance**: 
