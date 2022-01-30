# **Summary**
Random libary allows you to create randomly generated objects. This libary uses the Random DataType. You can use this module to effectively get random points in objects/regions and get random chances easily.
###  Getting a random chance is as easy as:
```lua
-- assuming the libary is placed in replicated storage
local Module = require(game.ReplicatedStorage.RandomLibary)
local myTable = {
	["Cool Item"] = {
		["Item"] = "COOL",
		["Chance"] = 10
	},
	["Not Cool Item"] = {
		["Item"] = "Epic",
		["Chance"] = 200
	}
}
print(Module:GetRandomChance(myTable))
```
### getting a random point is as easy as:

```lua
local Libary = require(game.ReplicatedStorage.RandomLibary)
local RandomCFrame = Libary:GetRandomPointInPart(script.Parent)
local Part = Instance.new("Part")
Part.Anchored =true
Part.Size = Vector3.new(1,1,1)
Part.CFrame = RandomCFrame
Part.Parent = workspace

```

 