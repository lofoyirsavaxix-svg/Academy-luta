local mt = getrawmetatable(game)
setreadonly(mt, false)
local oldNamecall = mt.__namecall
mt.__namecall = newcclosure(function(self, ...)
    local args = {...}
    if getnamecallmethod() == "Kick" then
        return nil -- Cancela o Kick
    end
    return oldNamecall(self, unpack(args))
end)

-- Função para auto farm level
function AutoFarmLevel()
    while true do
        -- Adapte para o seu jogo! Por exemplo, atacar mobs ou completar quests.
        game:GetService("ReplicatedStorage").RemoteEvents.GainXP:FireServer(100) -- exemplo fictício
        wait(1)
    end
end

-- Auto Supino (Bench Press)
function AutoSupino()
    while true do
        game:GetService("ReplicatedStorage").RemoteEvents.BenchPress:FireServer()
        wait(0.5)
    end
end

-- Auto Força
function AutoForca()
    while true do
        game:GetService("ReplicatedStorage").RemoteEvents.GainStrength:FireServer(50)
        wait(0.8)
    end
end

-- Auto Resistência
function AutoResistencia()
    while true do
        game:GetService("ReplicatedStorage").RemoteEvents.GainEndurance:FireServer(50)
        wait(0.8)
    end
end

-- Auto Farm NPCs por Level
function AutoFarmNPC(level)
    for _, npc in pairs(workspace.NPCs:GetChildren()) do
        if npc:FindFirstChild("Level") and npc.Level.Value == level then
            -- Atacar NPC ou iniciar combate
            game:GetService("ReplicatedStorage").RemoteEvents.AttackNPC:FireServer(npc)
            wait(1)
        end
    end
end

-- Threads para cada função (coroutine)
spawn(AutoFarmLevel)
spawn(AutoSupino)
spawn(AutoForca)
spawn(AutoResistencia)
spawn(function()
    while true do
        AutoFarmNPC(50)
        AutoFarmNPC(20)
        AutoFarmNPC(10)
        AutoFarmNPC(0)
        wait(3)
    end
end)

print("Script Anti Kick + AutoFarm iniciado!")# Academy-luta
