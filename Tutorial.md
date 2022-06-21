Welcome to the JozeniDS-Legacy wiki!

# Configure Settings
Opening the script will lead you to the main settings, configure to your liking:
```
local DataSettings = {
	--{DATA}--
	--Any changes made below are susceptible to a clean data wipe, or revert data to its previous.
	["Name"] = "DS_TestLV0-0-0"; --DataStore name for the entire game.
	["Scope"] = ""; --The scope of the datastore for a live game. Roblox officially discourages the use of Scope.
	["Key"] = "Plr_"; --prefix for key. Example: "Player_" is used for "Player_123456".

	--{FEATURES}--
	["FolderName"] = "PlayerData"; --Name of the folder that will appear under the Player.
	["LoadedName"] = "DataStoreLoaded"; --Name of attribute when the player successfully loads DataStore.

	["AutoSave"] = true; --set to true to enable auto saving.
	["SaveTime"] = 1; --time (in minutes) how often it should automatically save.

	["UseStudioScope"] = true; --set to true to use a different Scope for Studio only.
	["DevName"] = "DEV_DS_TestLV0-0-0"; --Name of the Data Store for Studio if UseStudioScope is true.
	["DevScope"] = ""; --Scope of the Data Store for Studio, if UseStudioScope is true.
	["DevKey"] = "Dev_"; --Key of the Data Store for Studio, if UseStudioScope is true.
}
```

# Retrieving Data Folder
For example, it is possible to retrieve the data store folder with the following code:
```
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(Player)
    --check if data store loaded
    if not Player:GetAttribute("DataStoreLoaded") then
        Player:GetAttributeChangedSignal("DataStoreLoaded"):Wait()
    end
    
    --find Player Data folder
    local PlayerData = Player:FindFirstChild(Player:GetAttribute("DataStoreLoaded"))
end)
```

# Changing Values
The Data Serializer Legacy version allows only Folders and ValueBase to be stored under PresetPlayerData, alongside their attributes.
Instances supported:
- Folder
- IntValue
- NumberValue
- BoolValue
- CFrameValue
- Vector3Value
- Color3Value
- BrickColorValue
- RayValue
- ObjectValue

Attribute data types supported:
- All data types are supported.

## Note
ObjectValue features unrestricted saving, meaning that storing any instance type is possible under this value object. This includes: Models, Beams, Full NPCs, Scripts, LocalScripts, MeshParts, Highlight, and everything else featured in the "Insert Object" menu.

### ObjectValue Limitations
`ObjectValue.Value` itself has no limitations, but the objects within it do.
Trying to save a property that references an Instance can be risky if the path to instance is not unique.

Examples of objects with a property referencing an Instance:
- `SurfaceGui.Adornee`
- `WeldConstraint.Part0`
- `Motor6D.Part0`
- `Beam.Attachment1`

The path to an Instance can be brought up by calling `Instance:GetFullName()`. If the path is not unique enough, the objects within the path should have their names changed to be unique. For example, if the path to `Beam.Attachment0` is, `Workspace.Part.Part.Part.Attachment`, it should be changed to `Workspace.Part.Part2.Part3.Attachment`.

### MeshParts and Scripts
MeshParts, Scripts, and SurfaceAppearance can persist, but they need to be present within the `ServerStorage` service.

* For scripts to save, the name must match with the one in ServerStorage.
* MeshParts and SurfaceAppearances must have matching copies containing the same Properties as the one in ServerStorage. Name will not matter.

### Deprecated Objects
Deprecated objects are objects that are no longer being maintained by Roblox engineers. These objects are supported in this script, but certain objects may not fully persist, meanining that there are certain properties of deprecated objects that may not save.

# Read and Write Requests Info
Roblox's Data Stores offer a limited amount of Read and Write requests within an experience, therefore it is important to know when this script is requesting to read and write.

- Player Joining, will read once.
- Player Leaving, will read and write once.
- If AutoSave is `true`, every `interval` will read and write.

## Making a Save Icon
While the Player's data is saving, `Player:GetAttribute("IsSavingData")` will be set to `true`, then `false` when it finishes saving data on the Player. 

How to use this in code:
```
local Players = game:GetService("Players")
local Player = Players.LocalPlayer

Player:GetAttributeChangedSignal("IsSavingData"):Connect(function()
    local isSaving = Player:GetAttribute("IsSavingData")
    if isSaving then
        -- do something with icon
    else
        -- stop icon
    end
end)
```

# Do I need to update this script?
If you only care about the basic needs, then no. Although, this repository will still be maintained to support newer object classes Roblox may add in the near future.