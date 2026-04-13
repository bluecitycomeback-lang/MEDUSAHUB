-- [[ MEDUSA HUB V57 - THE DEFINITIVE AUTO-SAVE EDITION ]] --

local lp = game:GetService("Players").LocalPlayer
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ProximityPromptService = game:GetService("ProximityPromptService")
local UserInputService = game:GetService("UserInputService")

-- Nettoyage
for _, v in pairs(lp.PlayerGui:GetChildren()) do
    if v.Name == "Rayfield" or v.Name == "MedusaStatsUI" then v:Destroy() end
end

-- [ 1. INITIALISATION RAYFIELD AVEC SAUVEGARDE ] --
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()
local Window = Rayfield:CreateWindow({
   Name = "MEDUSA HUB V57",
   LoadingTitle = "Medusa Hub v57",
   LoadingSubtitle = "Jnkie + Binds + Auto-Save",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "MedusaHubV57",
      FileName = "MainConfig"
   }
})

local cfg = {
    speed = false, meleeAimbot = false, semiTP = false,
    antiRagdoll = false, fastSteal = false, esp = false,
    infJump = false, savedPos = nil, meleeRange = 70, meleeSpeed = 58.76
}

local function notify(title, state)
    Rayfield:Notify({
        Title = title,
        Content = state and "Module est maintenant : ACTIVÉ" or "Module est maintenant : DÉSACTIVÉ",
        Duration = 2,
        Image = 4483362458,
    })
end

-- [ 2. ONGLETS ] --
local TabCombat = Window:CreateTab("COMBAT")
local TabTP = Window:CreateTab("TP & STEAL")
local TabMove = Window:CreateTab("MOUVEMENT")
local TabVisuals = Window:CreateTab("VISUELS")

-- COMBAT
local MeleeToggle = TabCombat:CreateToggle({
    Name = "Melee Aimbot (Jnkie Method)",
    CurrentValue = false,
    Flag = "MeleeAimbot",
    Callback = function(v) cfg.meleeAimbot = v end
})
TabCombat:CreateKeybind({
    Name = "Bind Melee", CurrentKeybind = "F", Flag = "BindF",
    Callback = function() cfg.meleeAimbot = not cfg.meleeAimbot; MeleeToggle:Set(cfg.meleeAimbot); notify("Melee Aimbot", cfg.meleeAimbot) end
})

local RagdollToggle = TabCombat:CreateToggle({
    Name = "Anti-Ragdoll Pro",
    CurrentValue = false,
    Flag = "AntiRagdoll",
    Callback = function(v) cfg.antiRagdoll = v end
})
TabCombat:CreateKeybind({
    Name = "Bind Anti-Ragdoll", CurrentKeybind = "G", Flag = "BindG",
    Callback = function() cfg.antiRagdoll = not cfg.antiRagdoll; RagdollToggle:Set(cfg.antiRagdoll); notify("Anti-Ragdoll", cfg.antiRagdoll) end
})

-- TP & STEAL
TabTP:CreateButton({Name = "SAVE BASE POS", Callback = function() cfg.savedPos = lp.Character.HumanoidRootPart.CFrame end})
TabTP:CreateToggle({Name = "AUTO-TP ON STEAL", CurrentValue = false, Flag = "SemiTP", Callback = function(v) cfg.semiTP = v end})
TabTP:CreateToggle({Name = "INSTANT STEAL", CurrentValue = false, Flag = "Steal", Callback = function(v) cfg.fastSteal = v end})
TabTP:CreateButton({Name = "EXECUTE TELEPORT LEFT", Callback = function()
    local hrp = lp.Character.HumanoidRootPart
    local pos = {Vector3.new(-455.89, -7.30, 57.81), Vector3.new(-457.32, -7.30, 104.57), Vector3.new(-486.00, -5.15, 102.53)}
    for i=1,#pos do hrp.CFrame = CFrame.new(pos[i]); task.wait(0.05) end
end})

-- MOUVEMENT
local SpeedToggle = TabMove:CreateToggle({
    Name = "Speed Boost (57)",
    CurrentValue = false,
    Flag = "Speed",
    Callback = function(v) cfg.speed = v end
})
TabMove:CreateKeybind({
    Name = "Bind Speed", CurrentKeybind = "Q", Flag = "BindQ",
    Callback = function() cfg.speed = not cfg.speed; SpeedToggle:Set(cfg.speed); notify("Speed Boost", cfg.speed) end
})

local JumpToggle = TabMove:CreateToggle({
    Name = "Infinite Jump",
    CurrentValue = false,
    Flag = "InfJump",
    Callback = function(v) cfg.infJump = v end
})
TabMove:CreateKeybind({
    Name = "Bind Jump", CurrentKeybind = "C", Flag = "BindC",
    Callback = function() cfg.infJump = not cfg.infJump; JumpToggle:Set(cfg.infJump); notify("Infinite Jump", cfg.infJump) end
})

-- VISUELS
TabVisuals:CreateToggle({Name = "Pink ESP", CurrentValue = false, Flag = "ESP", Callback = function(v) cfg.esp = v end})

-- [ 3. STATS UI DRAGGABLE BLACK ] --
local sg = Instance.new("ScreenGui", lp.PlayerGui); sg.Name = "MedusaStatsUI"; sg.ResetOnSpawn = false
local f = Instance.new("Frame", sg); f.Size = UDim2.new(0, 180, 0, 55); f.Position = UDim2.new(0.5, -90, 0, 10); f.BackgroundColor3 = Color3.new(0,0,0); f.Active = true; f.Draggable = true
Instance.new("UICorner", f); local st = Instance.new("UIStroke", f); st.Color = Color3.fromRGB(255, 105, 180); st.Thickness = 2
local t = Instance.new("TextLabel", f); t.Size = UDim2.new(1,0,1,0); t.BackgroundTransparency = 1; t.TextColor3 = Color3.fromRGB(255,105,180); t.Font = "GothamBold"; t.TextSize = 12
RunService.RenderStepped:Connect(function()
    local fps = math.floor(1/RunService.RenderStepped:Wait())
    local ping = game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValueString():match("%d+")
    t.Text = "  MEDUSA V57\n  FPS: "..fps.." | PING: "..ping.."ms"
end)

-- [ 4. LOGIQUE CORE ] --

-- TARGETING
local function getClosest()
    local target, dist = nil, cfg.meleeRange
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character.Humanoid.Health > 0 then
            local d = (p.Character.HumanoidRootPart.Position - lp.Character.HumanoidRootPart.Position).Magnitude
            if d < dist then target = p.Character.HumanoidRootPart; dist = d end
        end
    end
    return target
end

-- JUMP
UserInputService.JumpRequest:Connect(function()
    if cfg.infJump and lp.Character:FindFirstChild("HumanoidRootPart") then
        lp.Character.HumanoidRootPart.Velocity = Vector3.new(lp.Character.HumanoidRootPart.Velocity.X, 50, lp.Character.HumanoidRootPart.Velocity.Z)
    end
end)

-- MAIN LOOP
RunService.Heartbeat:Connect(function()
    local char = lp.Character
    if not char then return end
    local hrp, hum = char:FindFirstChild("HumanoidRootPart"), char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    if cfg.meleeAimbot then
        local target = getClosest()
        if target then
            hum.AutoRotate = false
            local targetPos = target.Position + (target.Velocity * 0.15)
            hrp.CFrame = CFrame.new(hrp.Position, Vector3.new(targetPos.X, hrp.Position.Y, targetPos.Z))
            hrp.Velocity = (targetPos - hrp.Position).Unit * cfg.meleeSpeed
            local tool = char:FindFirstChildOfClass("Tool")
            if tool then tool:Activate() end
        else hum.AutoRotate = true end
    end

    if cfg.speed and not cfg.meleeAimbot and hum.MoveDirection.Magnitude > 0 then
        hrp.Velocity = Vector3.new(hum.MoveDirection.X * 57, hrp.Velocity.Y, hum.MoveDirection.Z * 57)
    end

    if cfg.antiRagdoll then
        if hum:GetState() == Enum.HumanoidStateType.Physics or hum:GetState() == Enum.HumanoidStateType.Ragdoll then
            hum:ChangeState(Enum.HumanoidStateType.Running)
            pcall(function() require(lp.PlayerScripts.PlayerModule.ControlModule):Enable() end)
            for _, obj in ipairs(char:GetDescendants()) do if obj:IsA("Motor6D") then obj.Enabled = true end end
        end
    end
end)

-- AUTO-TP & STEAL LOOP
ProximityPromptService.PromptButtonHoldEnded:Connect(function(prompt, who)
    if who == lp and cfg.semiTP and (prompt.Name == "Steal" or prompt.ActionText == "Steal") and cfg.savedPos then
        local carpet = lp.Backpack:FindFirstChild("Flying Carpet")
        if carpet then lp.Character.Humanoid:EquipTool(carpet) end
        lp.Character.HumanoidRootPart.CFrame = cfg.savedPos
        task.wait(0.05)
        lp.Character.HumanoidRootPart.CFrame = CFrame.new(-481.88, -3.79, 138.02)
    end
end)

task.spawn(function()
    while task.wait(0.1) do
        if cfg.fastSteal then
            for _, v in pairs(workspace:GetDescendants()) do if v:IsA("ProximityPrompt") then v.HoldDuration = 0 end end
        end
        if cfg.esp then
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= lp and p.Character and not p.Character:FindFirstChild("MedusaESP") then
                    local h = Instance.new("Highlight", p.Character); h.Name = "MedusaESP"; h.FillColor = Color3.fromRGB(255, 105, 180)
                end
            end
        end
    end
end)

Rayfield:LoadConfiguration()
