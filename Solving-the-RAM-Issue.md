# Prebuilt Script


# Solving the RAM Issue

The downside of having a folder-based datastore in your game is that it can take up memory space at least for the client because every player will have their PlayerData folder replicated to all players in the server. To only have the LocalPlayer’s data folder, the other player data folders must be deleted as well as their ObjectValues using a LocalScript.

ObjectValue.Value's are stored in a folder under ReplicatedStorage named “DataTempFile”. Imagine if your game that has 200 players in a server, and a feature where players can build custom houses, and they all get put under ReplicatedStorage, it may lag the client while causing their game to crash.

To assist in solving the memory issue, I have provided some code that detects objects that do not belong to the LocalPlayer’s data folder and deletes the object, as well as deleting the other PlayerData folders that are not a part of the Local Player.

```
--[Made by Jozeni00]--
--Put this LocalScript into "game.StarterPlayer.StarterPlayerScripts"
--It destroys the PlayerData of other players in exchange for lighter memory usage.
--Detects other objects that do not belong to the player and deletes it.

--plr
local Players = game:GetService("Players")
local Player = Players.LocalPlayer or script.Parent.Parent

--replicated
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local DataTempFile = ReplicatedStorage:WaitForChild("DataTempFile")

--data folder
local loader = string.char(68, 83, 76, 111, 97, 100, 101, 100) -- "DSLoader"
if not Player:GetAttribute(loader) then
	Player:GetAttributeChangedSignal(loader):Wait()
end
local PlayerData = Player:FindFirstChild(Player:GetAttribute(loader))

--check temp file
function tempObjAdded()
	task.wait(0.1)
	if not PlayerData then
		return nil
	end
	
	--scan the temp file
	for i, v in pairs(DataTempFile:GetChildren()) do
		local foundObj = false
		
		--find matching obj
		for _, data in pairs(PlayerData:GetDescendants()) do
			if data:IsA("ObjectValue") then
				if data.Value then
					if data.Value == v then
						foundObj = true
						break
					end
				end
			end
		end
		
		if not foundObj then
			v:Destroy()
		end
	end
	
end

--player added function
function onPlayerEntered(plr)
	if plr == Player then
		return nil
	end
	
	--get plr data
	if not plr:GetAttribute(loader) then
		plr:GetAttributeChangedSignal(loader):Wait()
	end
	local PlrData = plr:FindFirstChild(plr:GetAttribute(loader))
	
	--scan for object values and destroy it
	for i, v in pairs(PlrData:GetDescendants()) do
		if v:IsA("ObjectValue") then
			if v.Value then
				v.Value:Destroy()
			end
		end
	end
	PlrData:Destroy()
end

--check existing players
for i, v in pairs(Players:GetPlayers()) do
	if v:IsA("Player") then
		local thread = coroutine.wrap(function()
			onPlayerEntered(v)
		end)
		thread()
	end
end

--check existing objects
local checkObj = coroutine.wrap(function()
	tempObjAdded()
end)
checkObj()

--events
Players.PlayerAdded:Connect(onPlayerEntered)
DataTempFile.ChildAdded:Connect(tempObjAdded)
--[Made by Jozeni00]--
```
