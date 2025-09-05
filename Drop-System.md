## Overview

The Drop System is an upgrade system that allows enemies to drop collectible items when defeated. Players can pick up these drops to receive random upgrade choices. Refer to [upgrades details](Upgrades-Slice-1) for more details.

## Designer Guide

### Setting Up the Drop System

1. **Add Drop System to Scene:**
   - Add the `DropSystem` prefab to the scene
       - `DropSystem` prefab can be found in `/Assets/Prefabs/DropSystem/DropSystem.prefab`
   - The DropSystem is a **singleton** - only one should exist per scene
   - Configure the drop chance percentage
   - Assign the drop pickup prefab (the spinning 3D model)

2. **Creating New Rarities:**
   - Use `Tools > Drop System > Create New Rarity Item`
   - Set display name ("Common", "Rare", "Ultra Rare", etc...)
   - Set drop chance percentage (1-100%)
   - Higher percentages = more likely to drop

3. **Creating New Drop Items:**
   - Use `Tools > Drop System > Create New Drop`
   - Fill in the drop name, description, and icon
   - Assign a rarity
   - The system will automatically create a script and prefab 
   - Go back to the drop system and add the new drop item! 
 

### Enemy Integration

This code runs when an enemy is defeated:

```csharp
DropSystem.Instance.TryDropItem(transform.position);
```

The system will:
1. Check the drop chance percentage
2. If successful, spawn a pickup at the enemy position
3. The pickup will spin and wait for player interaction

## Developer Guide

### Classes

#### DropSystem (Singleton)
- Manage all drops in the game
- Handles drop chance calculations
- Spawn pickup prefabs
- Trigger selection events

#### DropItemBase (Base Class)
- Base class for all drop items
- Override the `Activate()` method to implement functionality
- Contain drop metadata (name, description, icon, rarity)

#### DropPickup (Pickup Behavior)
- Handle the spinning 3D model behavior
- Detect player collision
- Trigger drop selection event

#### ItemRarity (ScriptableObject)
- Define rarity tiers
- Contain display name and drop chance

### Creating Custom Drops

When you create a new drop using the tool, you get a script template like this:

```csharp
using UnityEngine;

/// <summary>
/// HealthBoost drop implementation
/// </summary>
public class HealthBoost : DropItemBase
{
    /// <summary>
    /// Override to implement the drop's functionality
    /// </summary>
    public override void Activate()
    {
        base.Activate();
        
        Debug.Log($"Activating {GetDropName()} drop!");
    }
}
```

### Event System

The Drop System use events to notify the UI when a drop is picked up:

```csharp
public class UIDropHandler : MonoBehaviour
{
    private void OnEnable()
    {
        // Subscribe to drop pickup events
        DropSystem.Instance.OnDropPickedUp += HandleDropPickup;
    }

    private void OnDisable()
    {
        // Unsubscribe from events
        DropSystem.Instance.OnDropPickedUp -= HandleDropPickup;
    }

    private void HandleDropPickup(DropItemBase option1, DropItemBase option2)
    {
        // Show UI with both options
        ShowDropSelectionUI(option1, option2);
    }
    
    private void ShowDropSelectionUI(DropItemBase option1, DropItemBase option2)
    {
        // Display UI showing both drop options
        // Call DropSystem.Instance.SelectDropsOption(chosenOption);
        // Or call DropSystem.Instance.SalvageDrop(); to skip both
        // Name of the drop? option1.GetDropName();
        // Description of the drop? option1.GetDescription();
        // etc..
    }
}
```

### Drop Selection Flow

1. Enemy is defeated -> `TryDropItem()` called
2. System checks drop chance -> spawns pickup if successful
3. Player touch pickup -> `ShowDropSelection()` triggered 
4. System selects 2 random drops based on rarity
5. `OnDropPickedUp` event fired with both options
6. UI displays options to player
7. Player chooses -> UI calls `SelectDropsOption()` or `SalvageDrop()`
8. Finally, the chosen drop's `Activate()` method is called

### Sample Drop Implementations

**Health Potion:**
```csharp
public class HealthPotion : DropItemBase
{
    [SerializeField] private float healthIncrease = 10f;
    
    public override void Activate()
    {
        base.Activate();
        PlayerController.instance.GetHag().health.AddHealth(healthIncrease);
    }
}
```

## Questions to be considered:

**Q: How do I create drops that stack?**

A: In the drop's `Activate()` method, check if the upgrade already exists and increase its level instead of applying it again.

**Q: How do I test drops in the editor?**

A: Use the "Test Activate" button in the Drop List during play mode to test individual drops. 