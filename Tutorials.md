# Installation
- Get the model from the roblox marketplace
- Download the model directly from github

**Put the module inside `ServerScriptService`!**

# Getting Started
Here are a few guides on how to get started with uQueueService after installation
## Require the module

## Create a `Queue`
```lua
local SSS = game:GetService("ServerScriptService")
local Players = game:GetService("Players")

local uQueueService = require(SSS:WaitForChild("uQueueService"))
local Types = require(SSS:WaitForChild("uQueueService"):WaitForChild("Types"))

local queueParams : Types.Queue = {
    MinPlayers = 2,
    MaxPlayers = 4,
    Countdown = 3,
    PlaceId = 9618129346831261326489321694862134686213468698132468689132646871326486813264683216483264868312646312643612648612648613264,
    -- Pretend that's a real place id lmao
}

local newQueue = uQueueService.new(queueParams)
```

## Add players to a `Queue`
```lua
Players.PlayerAdded:Connect(function(plr)
    newQueue:AddPlayer(plr)
end)
```

## Remove players from a `Queue`
```lua
Players.PlayerRemoved:Connect(function(plr)
    newQueue:RemovePlayer(plr)
end)
```

# Apply teleport data
```lua
-- new script
local SSS = game:GetService("ServerScriptService")
local Players = game:GetService("Players")

local uQueueService = require(SSS:WaitForChild("uQueueService"))
local Types = require(SSS:WaitForChild("uQueueService"):WaitForChild("Types"))

local queueParams : Types.Queue = {
    MinPlayers = 2,
    MaxPlayers = 4,
    Countdown = 3,
    PlaceId = 5862384328632478273,
    
    TpData = "Hello world!"
    -- Can be any value
}

local newQueue = uQueueService.new(queueParams)
```
