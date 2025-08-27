# JSON Stats Notes  
**Presenter:** Andy  

- All character stats are stored in JSON.  
- Access them through the character script by clicking **Save to JSON** or **Load from JSON**.  
- Variables can be modified in the JSON script.  
- After editing, click **Load from JSON** to apply changes from JSON file to editor.   
- Any functionality changes made in the JSON affect **all respective prefabs** in the project.  
- Changes made in the Unity editor and saved to JSON will automatically update the JSON files.  
- As long as the file itself is saved, it can be reloaded.  
- Data is stored in **two places**:  
  - In the Unity editor  
  - In the JSON file  
- Force load from JSON on start will be implemented. 
- Branching note: JSON files are **not synced across branches** (each branch has its own).  
- Preferred workflow: Keep changes in the editor, then hit **Save to JSON**.  
- JSON functionality comes directly from the character script.  
- Creating a new prefab, changing the character name, and clicking **Save** will automatically generate a new JSON file.  
