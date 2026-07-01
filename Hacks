-- 🔥 CRAZY HACK v6 FULL HOOD (Bronx, Philly, Street Life)
local player = game.Players.LocalPlayer
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera

local espEnabled = false
local silentAimEnabled = false
local antiAimEnabled = false
local flyEnabled = false
local korbloxEnabled = false
local autoFarmEnabled = false
local speedVal = 100
local flySpeed = 100
local connections = {}

-- Korblox Legs
local function toggleKorblox(state)
    korbloxEnabled = state
    local char = player.Character
    if char and char:FindFirstChild("LowerTorso") then
        local left = char.LowerTorso.LeftUpperLeg
        local right = char.LowerTorso.RightUpperLeg
        if state then
            left.MeshId = "rbxassetid://902942093"
            right.MeshId = "rbxassetid://902942093"
            left.Transparency = 1; right.Transparency = 1
        else
            left.MeshId = ""; right.MeshId = ""
        end
    end
end

-- ESP
local function createESP(plr)
    if plr == player then return end
    local box = Drawing.new("Square"); box.Thickness=2; box.Color=Color3.new(1,0,0); box.Filled=false
    local name = Drawing.new("Text"); name.Size=16; name.Color=Color3.new(1,1,1); name.Outline=true
    
    local conn = RunService.RenderStepped:Connect(function()
        if not espEnabled or not plr.Character then return end
        local root = plr.Character:FindFirstChild("HumanoidRootPart")
        if root then
            local pos, on = Camera:WorldToViewportPoint(root.Position)
            if on then
                box.Visible = true; name.Visible = true
                box.Size = Vector2.new(2400/pos.Z, 3400/pos.Z)
                box.Position = Vector2.new(pos.X - box.Size.X/2, pos.Y - box.Size.Y/2)
                name.Text = plr.Name .. " | " .. math.floor((player.Character.HumanoidRootPart.Position - root.Position).Magnitude)
                name.Position = Vector2.new(pos.X, pos.Y-30)
            end
        end
    end)
    table.insert(connections, conn)
end

-- Silent Aim (basic)
local mt = getrawmetatable(game)
local oldNamecall = mt.__namecall
setreadonly(mt, false)
mt.__namecall = newcclosure(function(self, ...)
    local args = {...}
    if silentAimEnabled and getnamecallmethod() == "FireServer" and self.Name:find("Bullet") then
        local closest = nil
        local dist = math.huge
        for _, p in pairs(game.Players:GetPlayers()) do
            if p \~= player and p.Character and p.Character:FindFirstChild("Head") then
                local d = (p.Character.Head.Position - Camera.CFrame.Position).Magnitude
                if d < dist then dist = d; closest = p.Character.Head end
            end
        end
        if closest then args[1] = closest.Position end
    end
    return oldNamecall(self, unpack(args))
end)
setreadonly(mt, true)

-- Fly
local function toggleFly(state)
    flyEnabled = state
    local char = player.Character
    if not char then return end
    local root = char.HumanoidRootPart
    local bv = Instance.new("BodyVelocity"); bv.MaxForce = Vector3.new(9e9,9e9,9e9); bv.Parent = root
    local conn = RunService.RenderStepped:Connect(function()
        if not flyEnabled then bv:Destroy(); return end
        local dir = Vector3.new()
        if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + Camera.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - Camera.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - Camera.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + Camera.CFrame.RightVector end
        bv.Velocity = dir.Unit * flySpeed
    end)
    table.insert(connections, conn)
end

-- Anti Aim Spin
local function toggleAntiAim(state)
    antiAimEnabled = state
    if state then
        local conn = RunService.RenderStepped:Connect(function()
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.CFrame = player.Character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(20), 0)
            end
        end)
        table.insert(connections, conn)
    end
end

-- Auto Farm (simple loop)
local function toggleAutoFarm(state)
    autoFarmEnabled = state
    if state then
        spawn(function()
            while autoFarmEnabled and player.Character do
                -- Adjust for your game (cash pickup, etc.)
                wait(1)
            end
        end)
    end
end

local function createMainUI(mode)
    -- Your original selector + UI frame code here (title, tabs, buttons)
    -- Insert toggles like this in appropriate tabs:
    -- ESP, Silent Aim, Fly, Korblox, Anti-Aim, Auto Farm, etc.
    print("FULL HOOD PACK LOADED - Bronx/Philly/Street Life optimized")
end

-- Selector buttons (keep original)
simBtn.MouseButton1Click:Connect(function() createMainUI("Simulator") end)
hoodBtn.MouseButton1Click:Connect(function() createMainUI("Hood") end)

print("Crazy v6 Realistic Hood loaded")
