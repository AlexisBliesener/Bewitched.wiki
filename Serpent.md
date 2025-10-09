# Serpent

## Overview

- **Name**: Serpent  
- **Type**: Mid range  
- **Stage Range**: 2, 3  
- **Threat Level**: Moderate to High  
- **Biome**: Caverns, Ritual laboratory
- **Role**: Zone controller  
- **Concept Image**: [Serpent](https://drive.google.com/file/d/1_UG_eubep5hHEvWz4Gd86Qr-wI2WWc2-/view?usp=sharing)
- **Mood Board**: [Mood Board](Mood-Board)

---

## Behavior & AI

### Core Behavior
- **Aggression Type**: Predatorial and aggressive  
- **Attack Pattern**: Tries to flank around enemies, using it's snag and drag ability as often as possible. 
  - Does not hunt in packs, works alone
  - No low health difference in AI
  - Is stunned for a second after it uncoils from its grab attack. 
  - Super aggressive, it is hunting for a meal.

### Movement
- Ground  
- **Speed**: Low acceleration, High max speed. Can chase but gets zoned out
- **Pathfinding**: Slithers smoothly around obstacles. Prefers tight areas.

---

## Combat Stats

| Attribute         | Value  | Notes                                      |
|------------------|--------|--------------------------------------------|
| Health           |  | Fairly durable but not tanky               |
| Damage           |  | Bite is quick and punishing                |
| Armor            |  | Natural scales provide slight resistance   |
| Attack Cooldown  |  | Alternates between bite and coil           |
| Range            |  | Mid-range coil strike zone                 |
| Magnetism        |  | Very High                                  |
| Speed            |  | Glides quickly when aggressive             |

---

## Abilities & Attacks

### Primary: Bite
- **Type**: Short range, spot  
- **Description**: Coils backwards, staying on the ground, bringing it's body together, then shooting forward to bite the target in front of it. Shorter range attack. Telegraphed through the coil to the side.

### Secondary: Snag and Drag
- **Type**: short - Mid range, small area  
- **Description**: 
  - The serpent will rise upwards, raising it's head off the ground, about half of the body following, like a snake charmer or cobra that rears to strike. 
  - It will then shoot a tongue forward, reaching out to grab anything at medium range, aimed with the crosshair. Upon reaching it's full range, or running into something, a small area hitbox will grab anything within a small area, but large enough to possibly grab a few enemies.
  - The serpent will reel them in, and then coil around the enemy(ies) and begin to strangle them.
  - ~~If the character being constricted has a jump, the character can spam their jump to get out of this grab, such as the Witch/Hag or Dryad.~~
  - The coil will last about 2 seconds max, dealing a tick of damage 3 times per second. Damage is a bonus, CC is the point.
  - If the coil would kill all targets within it's grasp, the coil will end early, entering it's uncoil animation. For instance, if the player was in another enemy body, this uncoil animation would give them a chance to get away before getting instantly killed as the witch.
    - Search up Viper tongue grab from XCOM 2, this is the exact inspiration for this ability
  - Player can possess another enemy without exiting this state. Both the Serpent and it's coiled enemy will remain restrained
---

## Death Behavior
- **Death Effect**: Body violently thrashes before collapsing. 
  - Will twitch it's tail back and forth a bit, while it shrivels on its side. 
    - yellow light: the serpent will lay around for a while, with the area around the head acting as a danger zone, allowing the serpent to still potentially bite a close target for a few seconds after it dies.
       - Small window where this is not active, so that a player can get away before this is active.


- **Upgrade Drop Chance**: 
