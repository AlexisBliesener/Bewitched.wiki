## Overview

`LevelManager` is a **singleton system** which manages stages and levels for the game.

---

## Designer Guide

### Adding Stages and Levels

1. Select the `LevelManager` GameObject in the **Hierarchy**. \[If it wasn't there, feel free to drop one from the prefab folder -> LevelManager, but remember it should be only one LevelManager object in the scene!]
2. In the **Inspector**, find the **Level Data** section.
3. Click **"Add Stage"** to create a new stage.
4. Inside each stage:

   * Click **"Add Level"** to add a new level.
   * Use the **dropdown** to select a level (The list comes from the Build Settings).
   * Enable **"Is Randomized"** if you want levels to play in random order.
5. To remove stages or levels, click **"Remove Stage"** or **"Remove Last Level"**.
6. Changes are **automatically saved** to JSON and the latest data is loaded whenever the object is opened.

**Notes for Designers:**

* Randomized stages will not repeat levels.

---

## Developer Guide

### Accessing the Singleton

```csharp
LevelManagerFull.Instance
```

### Events

* **OnLevelLoaded (string levelName)**: Triggered when a level is loaded
* **OnStageChanged (string stageName)**: Triggered when it moves to a new stage

### Example:

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GameEventListener: MonoBehaviour
{
    private void OnEnable()
    {
        LevelManagerFull.Instance.OnLevelLoaded += HandleLevelLoaded;
        LevelManagerFull.Instance.OnStageChanged += HandleStageChanged;
    }

    private void OnDisable()
    {
        LevelManagerFull.Instance.OnLevelLoaded -= HandleLevelLoaded;
        LevelManagerFull.Instance.OnStageChanged -= HandleStageChanged;
    }

    private void HandleLevelLoaded(string levelName)
    {
        Debug.Log("Now loading: " + levelName);
    }

    private void HandleStageChanged(string stageName)
    {
        Debug.Log("Moved to: " + stageName);
    }
}
```

### Loading Levels

* **Load next level:**

```csharp
LevelManagerFull.Instance.LoadNextLevel();
```

---

## JSON Data

* Stored at: `Application.dataPath/JSON/levels/LevelData.json`
* Automatically loaded when the editor opens or the game start.
* Automatically saved whenever the designer edit the stages or the levels in the inspector.
