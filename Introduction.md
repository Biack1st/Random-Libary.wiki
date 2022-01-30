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
Getting a random chance requires **at least 1 argument**. The input should have a table with multiple mini-tables. Structured as:
```lua
local Loot = {
	["Object1"] = {
		["Chance"] = 100 -- each mini-table must have an index in it called "Chance". 
	}
}
```
  The second argument inside the :GetRandomChance function is what the function will return from what it got. **This argument is not required**. By default, it will return the mini-table the script got. But with the second argument, you can make the script return a certain index(via number or string) from the mini-table the script got. You can do so by doing:
```lua
local Libary = require(game.ReplicatedStorage.RandomLibary)
local Loot = {
	["Object1"] = {
		["Chance"] = 100, -- each mini-table must have an index in it called "Chance". 
		["Name"] = "Object1", -- the name of our object(not required)
	}
}
Libary:GetRandomChance(Loot, "Name") -- returns the "Name" index from the mini-table the script got.
```

## This library can also get a random point inside models, parts, and regions!
### Yep! You can also use this module to get a random point inside objects! This section will cover this functionality of the Library. 

This library can effectively get a random point inside objects. In order to get a random point inside a part you must use the `:GetRandomPointInPart` function. This function expects **1 argument**. The desired part you'd like to get a random point from. **This function will return a CFrame. **

### Example Code:
```lua
--- script inside part
local Library = require(game.ReplicatedStorage.RandomLibary)
local RandomPoint = Library:GetRandomPointInPart(script.Parent) -- gets a random point inside the part
local NewPart = Instance.new("Part") -- creates a new part
NewPart.Anchored = true
NewPart.CFrame = RandomPoint -- sets the new part's cframe to the random point
NewPart.Parent = workspace -- sets the part's parent to workspace.
```

## Getting a random point inside a model

In order to get a random point inside a model, you must use the `:GetRandomPointInModel`. This function expects 1 argument, the desired model of which you'd like to get a random point from. **This function will return a cframe**

### Example Code:
```lua
--- script inside a model
local Library = require(game.ReplicatedStorage.RandomLibary)
local RandomPoint = Library:GetRandomPointInModel(script.Parent) -- gets a random point inside the model
local NewPart = Instance.new("Part") -- creates a new part
NewPart.Anchored = true
NewPart.CFrame = RandomPoint -- sets the new part's cframe to the random point
NewPart.Parent = workspace
```


## Getting a random point in a Region3
In order to get a random point inside a region, you must use the function `:GetRandomPointInRegion`. This function expects 2 arguments. The region's Size and CFrame. **This function will return a CFrame**.

**Example Code:**
```lua
--- script inside a Part.
local Library = require(game.ReplicatedStorage.RandomLibary)
local Region = Region3.new(script.Parent.Position - script.Parent.Size/2, script.Parent.Position + script.Parent.Script/2) -- gets the dimensions of the part and makes it into a region.
local RandomPoint = Library:GetRandomPointInRegion(Region.Size, Region.CFrame) -- gets random point
local Part = Instance.new("Part") -- creates part
Part.CFrame = RandomPoint 
Part.Anchored = true
Part.Parent = workspace

```



