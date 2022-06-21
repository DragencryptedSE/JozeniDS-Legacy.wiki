# DataSerializer

## Properties

### DataStores
`dictionary` DataSerializer.DataStores 
```
A dictionary list of DataStores currently in use.
```

## Methods

### GetStore
[DataStore](https://github.com/DragencryptedSE/JozeniDS-2.0/wiki/API-Documentation#datastore) DataSerializer:GetStore([string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) name, [DataStoreOptions](https://developer.roblox.com/en-us/api-reference/class/DataStoreOptions) options) 
```
Gets the data store from DataStoreService.
```
**Defaults**
- name = `""` (optional)
- options = `nil` (optional)

**Returns**
[DataStore](https://github.com/DragencryptedSE/JozeniDS-2.0/wiki/API-Documentation#datastore) object with usable functions.

***
### SetRetries
`void` DataSerializer:SetRetries([int](https://developer.roblox.com/en-us/api-reference/lua-docs/math) retries, [double](https://developer.roblox.com/en-us/api-reference/lua-docs/math) delay)
```
Sets the number of retries and the time of delay (in seconds) in between retries.
```
**Defaults** 
- retries = `3` (optional)
- delay = `2.0` (optional)

# DataStore

## Properties

### GlobalDataStore
[GlobalDataStore](https://developer.roblox.com/en-us/api-reference/class/GlobalDataStore) DataStore.GlobalDataStore 
```
The GlobalDataStore currently being used.
```

## Methods

### Get
[Folder](https://developer.roblox.com/en-us/api-reference/class/Folder), `dictionary`, `variant` DataStore:Get([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key, [array](https://developer.roblox.com/en-us/api-reference/lua-docs/table) userids, [DataStoreSetOptions](https://developer.roblox.com/en-us/api-reference/class/DataStoreSetOptions) options) `[Yields]`
```
Initializes/gets the data store folder for the player. If the folder does not exist, it will make a new one and parent it to the player. 
If the player does not have old data, then PresetPlayerData will be set as the new default data for the player. 
plr:SetAttribute("DataStoreLoaded", folderName: string) is called after the player finishes loading, returns the name of Folder.
```
**Defaults**
- plr = `Player`
- key = `string`
- userids = `nil` (optional)
- options = `nil` (optional)

**Returns**
- the Folder of PlayerData that is parented to the player, 
- a dictionary of serialized PlayerData, 
- [DataStoreKeyInfo](https://developer.roblox.com/en-us/api-reference/class/DataStoreKeyInfo) object if the player has played before, or [Version Identifier](https://developer.roblox.com/en-us/api-reference/class/DataStoreObjectVersionInfo) object if the player is new. 

If an error occured while retrieving Player data, then only the Folder will be returned.

***
### Update
`void` DataStore:Update([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key) `[Yields]`
```
Serializes the folder, then sends it to the Data Store.
plr:SetAttribute("IsSavingData", true) is called first, while DataStore is updating data.
plr:SetAttribute("IsSavingData", false) is called after the DataStore finishes updating data.
```
**Defaults**
- plr = `Player`
- key = `string`

***
### CleanUpdate
`void` DataStore:CleanUpdate([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key) `[Yields]`
```
Same as DataStore:Update() except it also cleans up debris from ObjectValues.
This is only recommended to use when the player is removing.
plr:SetAttribute("IsSavingData", true) is called first, while DataStore is updating data.
plr:SetAttribute("IsSavingData", false) is called after the DataStore finishes updating data.
```
**Defaults**
- plr = `Player`
- key = `string`

***
### Remove
`dictionary`, [DataStoreKeyInfo](https://developer.roblox.com/en-us/api-reference/class/DataStoreKeyInfo) DataStore:Remove([string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key) `[Yields]`
```
Deletes the key associated with this DataStore.
```
**Defaults**
- key = `string`

**Returns**
- a dictionary of the old deleted data,
- [DataStoreKeyInfo](https://developer.roblox.com/en-us/api-reference/class/DataStoreKeyInfo) object.