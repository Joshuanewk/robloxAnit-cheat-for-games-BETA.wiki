Welcome to the robloxAnit-cheat-for-games-BETA Anit-cheat
we will give you the tools and code to get the hacker's out of here 
you are here for the code but dont just get the code yet REDE THIS this code is in (BETA) so some bug's will be find if you find the bug's tell us or emeil us here rorojididdfd@gmail.com to tell us to fix some bug's 
and your pc can get killed becues this code has some bad suff so a hacker can Dela with it 
now here's the code 


local Players = game:GetService("Players")
local ChatService = game:GetService("Chat")
local BannedPlayers = {}

local function BanPlayer(player)
    if not BannedPlayers[player.UserId] then
        BannedPlayers[player.UserId] = true
        
        local banMessage = "You have been banned for violating the game's rules."
        ChatService:ChatSystemMessage(Enum.ChatColor.Red, player.Name .. " has been banned for hacking and making the game unplayable.")
        player:Kick(banMessage)

        wait(2) -- Wait for a short time before sending the message
        player:Chat("Your a egg head lol") -- Send the message to the banned player
    end
end

local function CheckForHacks(player)
    local detectedHacks = false -- Replace with actual hack detection logic
    
    if detectedHacks then
        BanPlayer(player)
    end
end

local function OnPlayerChatted(message, player)
    if message:lower() == "/hack" then
        BanPlayer(player)
    end
end

local function RunHackDetection()
    for _, player in pairs(Players:GetPlayers()) do
        CheckForHacks(player)
    end
end

local detectionInterval = 5
while true do
    local success, error = pcall(RunHackDetection)
    if not success then
        print("Error in hack detection:", error)
    end
    wait(detectionInterval)
end

Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(message)
        OnPlayerChatted(message, player)
    end)
end)
