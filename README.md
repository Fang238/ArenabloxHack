local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")
local hum = char:WaitForChild("Humanoid")
local teleportLocations = {
    ["Огнемёт"] = CFrame.new(17.739736557006836, 35.665313720703125, -99.67481231689453),
    ["Динамит"] = CFrame.new(-72.24799346923828, 18.665285110473633, -59.04986572265625),
    ["Банан"] = CFrame.new(-34.89728927612305, 19.165294647216797, -55.90883255004883),
    ["Лазерный пистолет"] = CFrame.new(28.7291202545166, 35.665313720703125, -116.33309936523438),
    ["Мачете"] = CFrame.new(25.52378273010254, 4.065282821655273, -54.18965911865244),
    ["Пружинка"] = CFrame.new(-43.26670455932617, 4.065282821655273, -52.34288787841797),
    ["Аптечка"] = CFrame.new(-0.40416526794433594, 51.76531982421875, -88.80931854248047),
    ["Меч"] = CFrame.new(-15.0217485, 250.965179, -92.1978912, 0.030180461, -2.55390979e-08, 0.999544442, 4.41328467e-08, 1, 2.42181812e-08, -0.999544442, 4.33818279e-08, 0.030180461),
    ["Табличка"] = CFrame.new(-18.6507416, 119.465157, -93.7912979, -0.999587834, -1.17174196e-07, -0.0287091229, -1.16734803e-07, 1, -1.69811418e-08, 0.0287091229, -1.36227882e-08, -0.999587834)
}

local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Переменные состояний
local states = {
    flying = false, flySpeed = 50, flyConnection = nil,
    esp = false, espObjects = {},
    aimbot = false, aimbotConnection = nil, aimbotFOV = 200, aimbotSmooth = 5,
    autoFarm = false, autoFarmConnection = nil,
    savedPositions = {},
    infiniteJump = false,
    fov = false, originalFOV = workspace.CurrentCamera.FieldOfView,
    invisible = false, noclip = false, noclipConnection = nil,
    speedHack = false, originalSpeed = 16,
    killAura = false, killAuraConnection = nil, killAuraRange = 20,
    autoParry = false, autoParryConnection = nil,
    wallHack = false, silentAim = false,
    rapidFire = false, infiniteAmmo = false,
    autoHeal = false, autoHealConnection = nil, autoHealThreshold = 50,
    antiKick = true, antiBan = true,
    spinBot = false, spinConnection = nil,
    bhop = false, bhopConnection = nil,
    xray = false, xrayParts = {},
    tracers = false, tracerObjects = {},
    chams = false, chamsObjects = {}
}

-- GUI Initialization (оптимизированная)
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = player:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Name = "ArenaBloxV3"

local function createInstance(class, props)
    local inst = Instance.new(class)
    for k, v in pairs(props) do inst[k] = v end
    return inst
end

local BackgroundBlur = createInstance("Frame", {
    Parent = ScreenGui, BackgroundColor3 = Color3.fromRGB(0, 0, 0),
    BackgroundTransparency = 0.3, BorderSizePixel = 0,
    Size = UDim2.new(1, 0, 1, 0), Visible = true, ZIndex = 1
})

local MainFrame = createInstance("Frame", {
    Parent = ScreenGui, BackgroundColor3 = Color3.fromRGB(20, 20, 25),
    BorderSizePixel = 0, Position = UDim2.new(0.5, -300, 0.5, -320),
    Size = UDim2.new(0, 600, 0, 640), Visible = true, ZIndex = 2
})

createInstance("UICorner", {CornerRadius = UDim.new(0, 16), Parent = MainFrame})
createInstance("UIStroke", {
    Color = Color3.fromRGB(100, 60, 255), Thickness = 2,
    Transparency = 0.5, Parent = MainFrame
})

local GradientOverlay = createInstance("Frame", {
    Parent = MainFrame, BackgroundColor3 = Color3.fromRGB(255, 255, 255),
    BackgroundTransparency = 0.95, BorderSizePixel = 0,
    Size = UDim2.new(1, 0, 0, 100), ZIndex = 3
})

createInstance("UIGradient", {
    Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, Color3.fromRGB(138, 43, 226)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 191, 255))
    }, Rotation = 45, Parent = GradientOverlay
})
local Title = createInstance("TextLabel", {
    Parent = MainFrame, BackgroundTransparency = 1,
    Position = UDim2.new(0, 20, 0, 20), Size = UDim2.new(1, -100, 0, 35),
    Font = Enum.Font.GothamBold, Text = "ARENA BLOX V3.0 ULTIMATE",
    TextColor3 = Color3.fromRGB(255, 255, 255), TextSize = 24,
    TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 4
})

local Subtitle = createInstance("TextLabel", {
    Parent = MainFrame, BackgroundTransparency = 1,
    Position = UDim2.new(0, 20, 0, 50), Size = UDim2.new(1, -100, 0, 20),
    Font = Enum.Font.Gotham, Text = "Ultimate Cheat Hub - Private Edition",
    TextColor3 = Color3.fromRGB(150, 150, 170), TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 4
})

local function createButton(parent, text, color)
    local btn = createInstance("TextButton", {
        Parent = parent, BackgroundColor3 = color or Color3.fromRGB(255, 60, 80),
        BorderSizePixel = 0, Size = UDim2.new(0, 35, 0, 35),
        Font = Enum.Font.GothamBold, TextColor3 = Color3.fromRGB(255, 255, 255),
        TextSize = 18, Text = text, ZIndex = 5
    })
    createInstance("UICorner", {CornerRadius = UDim.new(0, 8), Parent = btn})
    return btn
end

local CloseButton = createButton(MainFrame, "✕", Color3.fromRGB(255, 60, 80))
CloseButton.Position = UDim2.new(1, -50, 0, 20)

local MinimizeButton = createButton(MainFrame, "—", Color3.fromRGB(255, 200, 60))
MinimizeButton.Position = UDim2.new(1, -95, 0, 20)

-- Tabs
local TabContainer = createInstance("Frame", {
    Parent = MainFrame, BackgroundTransparency = 1,
    Position = UDim2.new(0, 20, 0, 90), Size = UDim2.new(1, -40, 0, 45), ZIndex = 3
})

local tabs = {"Teleports", "Player", "Combat", "Exploit", "Misc", "Settings"}
local tabButtons = {}
local tabContents = {}

for i, name in ipairs(tabs) do
    local tab = createInstance("TextButton", {
        Parent = TabContainer, BackgroundColor3 = Color3.fromRGB(30, 30, 38),
        BorderSizePixel = 0, Position = UDim2.new((i-1) * 0.167, 0, 0, 0),
        Size = UDim2.new(0.16, 0, 1, 0), Font = Enum.Font.GothamBold,
        Text = name, TextColor3 = Color3.fromRGB(150, 150, 170),
        TextSize = 11, ZIndex = 4
    })
    createInstance("UICorner", {CornerRadius = UDim.new(0, 10), Parent = tab})
    createInstance("UIStroke", {
        Color = Color3.fromRGB(60, 60, 80), Thickness = 1,
        Transparency = 0.7, Parent = tab
    })
    tabButtons[name] = tab
end

local ContentFrame = createInstance("Frame", {
    Parent = MainFrame, BackgroundTransparency = 1,
    Position = UDim2.new(0, 20, 0, 150), Size = UDim2.new(1, -40, 1, -170), ZIndex = 3
})

-- Функция создания контента вкладки
local function createTabContent()
    local content = createInstance("ScrollingFrame", {
        Parent = ContentFrame, BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 1, 0), CanvasSize = UDim2.new(0, 0, 0, 0),
        ScrollBarThickness = 4, ScrollBarImageColor3 = Color3.fromRGB(100, 60, 255),
        BorderSizePixel = 0, Visible = false, ZIndex = 4
    })
    createInstance("UIListLayout", {
        Parent = content, SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, 12)
    })
    createInstance("UIPadding", {
        Parent = content, PaddingLeft = UDim.new(0, 5), PaddingRight = UDim.new(0, 5),
        PaddingTop = UDim.new(0, 5), PaddingBottom = UDim.new(0, 5)
    })
    return content
end

for _, name in ipairs(tabs) do
    tabContents[name] = createTabContent()
end
-- Оптимизированная функция создания кнопки
local function createAnimatedButton(parent, text, callback)
    local Button = createInstance("TextButton", {
        Parent = parent, BackgroundColor3 = Color3.fromRGB(45, 45, 55),
        BorderSizePixel = 0, Size = UDim2.new(1, 0, 0, 50),
        Font = Enum.Font.GothamBold, Text = text,
        TextColor3 = Color3.fromRGB(255, 255, 255), TextSize = 14, ZIndex = 5
    })
    
    createInstance("UICorner", {CornerRadius = UDim.new(0, 12), Parent = Button})
    createInstance("UIGradient", {
        Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, Color3.fromRGB(80, 50, 180)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(50, 140, 220))
        }, Rotation = 45, Parent = Button
    })
    
    local stroke = createInstance("UIStroke", {
        Color = Color3.fromRGB(120, 80, 255), Thickness = 2,
        Transparency = 0.5, Parent = Button
    })
    
    Button.MouseEnter:Connect(function()
        stroke.Transparency = 0.2
        TweenService:Create(Button, TweenInfo.new(0.2), {Size = UDim2.new(1, 0, 0, 52)}):Play()
    end)
    
    Button.MouseLeave:Connect(function()
        stroke.Transparency = 0.5
        TweenService:Create(Button, TweenInfo.new(0.2), {Size = UDim2.new(1, 0, 0, 50)}):Play()
    end)
    
    if callback then Button.MouseButton1Click:Connect(callback) end
    return Button
end

-- Функция создания ползунка
local function createSlider(parent, labelText, min, max, default, callback)
    local Container = createInstance("Frame", {
        Parent = parent, BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 80), ZIndex = 5
    })
    
    local Label = createInstance("TextLabel", {
        Parent = Container, BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 25), Font = Enum.Font.GothamBold,
        Text = labelText .. ": " .. default, TextColor3 = Color3.fromRGB(200, 200, 220),
        TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 5
    })
    
    local SliderFrame = createInstance("Frame", {
        Parent = Container, BackgroundColor3 = Color3.fromRGB(35, 35, 45),
        Position = UDim2.new(0, 0, 0, 30), Size = UDim2.new(1, 0, 0, 45),
        BorderSizePixel = 0, ZIndex = 5
    })
    
    createInstance("UICorner", {CornerRadius = UDim.new(0, 10), Parent = SliderFrame})
    
    local Fill = createInstance("Frame", {
        Parent = SliderFrame, BackgroundColor3 = Color3.fromRGB(100, 60, 255),
        Size = UDim2.new((default - min) / (max - min), 0, 1, 0),
        BorderSizePixel = 0, ZIndex = 6
    })
    
    createInstance("UICorner", {CornerRadius = UDim.new(0, 10), Parent = Fill})
    
    local function updateSlider(input)
        local pos = math.clamp((input.Position.X - SliderFrame.AbsolutePosition.X) / SliderFrame.AbsoluteSize.X, 0, 1)
        local value = math.floor(min + (max - min) * pos)
        Fill.Size = UDim2.new(pos, 0, 1, 0)
        Label.Text = labelText .. ": " .. value
        if callback then callback(value) end
    end
    
    SliderFrame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            updateSlider(input)
            local con
            con = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    con:Disconnect()
                end
            end)
        end
    end)
    
    SliderFrame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement then
            if UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
                updateSlider(input)
            end
        end
    end)
    
    return Container
end

-- ===== TELEPORTS TAB =====
local TeleportsContent = tabContents["Teleports"]
TeleportsContent.Visible = true

for name, cframe in pairs(teleportLocations) do
    createAnimatedButton(TeleportsContent, name, function()
        if hrp and hrp.Parent then hrp.CFrame = cframe end
    end)
end
createAnimatedButton(TeleportsContent, "💾 Сохранить позицию", function()
    if hrp and hrp.Parent then
        table.insert(states.savedPositions, hrp.CFrame)
        warn("Позиция сохранена! Всего: " .. #states.savedPositions)
    end
end)

createAnimatedButton(TeleportsContent, "📍 Вернуться к позиции", function()
    if #states.savedPositions > 0 and hrp and hrp.Parent then
        hrp.CFrame = states.savedPositions[#states.savedPositions]
    end
end)

TeleportsContent.CanvasSize = UDim2.new(0, 0, 0, #TeleportsContent:GetChildren() * 62)

-- ===== PLAYER TAB =====
local PlayerContent = tabContents["Player"]

createSlider(PlayerContent, "⚡️ Скорость", 16, 200, 16, function(val)
    if hum and hum.Parent then hum.WalkSpeed = val end
end)

createSlider(PlayerContent, "🦘 Прыжок", 50, 300, 50, function(val)
    if hum and hum.Parent then hum.JumpPower = val end
end)

createSlider(PlayerContent, "❤️ HP", 100, 10000, 100, function(val)
    if hum and hum.Parent then
        hum.MaxHealth = val
        hum.Health = val
    end
end)

createAnimatedButton(PlayerContent, "👻 Невидимость: Выкл", function()
    states.invisible = not states.invisible
    if not char or not char.Parent then return end
    
    for _, part in pairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            part.Transparency = states.invisible and 1 or 0
        elseif part:IsA("Decal") then
            part.Transparency = states.invisible and 1 or 0
        end
    end
end)

createAnimatedButton(PlayerContent, "🚀 NoClip: Выкл", function()
    states.noclip = not states.noclip
    if states.noclip then
        states.noclipConnection = RunService.Stepped:Connect(function()
            if char and char.Parent then
                for _, part in pairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then part.CanCollide = false end
                end
            end
        end)
    else
        if states.noclipConnection then states.noclipConnection:Disconnect() end
    end
end)

createAnimatedButton(PlayerContent, "✈️ Полёт: Выкл", function()
    states.flying = not states.flying
    if states.flying then
        local bg = Instance.new("BodyGyro", hrp)
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        
        local bv = Instance.new("BodyVelocity", hrp)
        bv.Velocity = Vector3.new(0, 0, 0)
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        
        states.flyConnection = RunService.Heartbeat:Connect(function()
            if not hrp or not hrp.Parent then return end
            bg.CFrame = workspace.CurrentCamera.CFrame
            local dir = Vector3.new(0, 0, 0)
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + workspace.CurrentCamera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - workspace.CurrentCamera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - workspace.CurrentCamera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + workspace.CurrentCamera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.E) then dir = dir + Vector3.new(0, 1, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.Q) then dir = dir - Vector3.new(0, 1, 0) end
            bv.Velocity = dir * states.flySpeed
        end)
    else
        if states.flyConnection then states.flyConnection:Disconnect() end
        if hrp and hrp.Parent then
            for _, v in pairs(hrp:GetChildren()) do
                if v:IsA("BodyGyro") or v:IsA("BodyVelocity") then v:Destroy() end
            end
        end
    end
end)

createAnimatedButton(PlayerContent, "🔄 Бесконечный прыжок: Выкл", function()
    states.infiniteJump = not states.infiniteJump
end)

UserInputService.JumpRequest:Connect(function()
    if states.infiniteJump and hum and hum.Parent then
        hum:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)
createAnimatedButton(PlayerContent, "🏃 Bunny Hop: Выкл", function()
    states.bhop = not states.bhop
    if states.bhop then
        states.bhopConnection = RunService.Heartbeat:Connect(function()
            if hum and hum.Parent and UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    else
        if states.bhopConnection then states.bhopConnection:Disconnect() end
    end
end)

PlayerContent.CanvasSize = UDim2.new(0, 0, 0, #PlayerContent:GetChildren() * 70)

-- ===== COMBAT TAB =====
local CombatContent = tabContents["Combat"]

createSlider(CombatContent, "🎯 Аимбот FOV", 50, 500, 200, function(val)
    states.aimbotFOV = val
end)

createSlider(CombatContent, "🎯 Плавность", 1, 20, 5, function(val)
    states.aimbotSmooth = val
end)

createAnimatedButton(CombatContent, "🎯 Аимбот: Выкл", function()
    states.aimbot = not states.aimbot
    if states.aimbot then
        states.aimbotConnection = RunService.Heartbeat:Connect(function()
            local nearestPlayer, shortestDistance = nil, math.huge
            local cam = workspace.CurrentCamera
            local screenCenter = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
            
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= player and p.Character and p.Character:FindFirstChild("Head") then
                    local head = p.Character.Head
                    local screenPos, onScreen = cam:WorldToViewportPoint(head.Position)
                    
                    if onScreen then
                        local distance = (Vector2.new(screenPos.X, screenPos.Y) - screenCenter).Magnitude
                        if distance < states.aimbotFOV and distance < shortestDistance then
                            shortestDistance = distance
                            nearestPlayer = head
                        end
                    end
                end
            end
            
            if nearestPlayer then
                local targetPos = nearestPlayer.Position
                local currentCF = cam.CFrame
                local targetCF = CFrame.new(currentCF.Position, targetPos)
                cam.CFrame = currentCF:Lerp(targetCF, 1 / states.aimbotSmooth)
            end
        end)
    else
        if states.aimbotConnection then states.aimbotConnection:Disconnect() end
    end
end)

createAnimatedButton(CombatContent, "🔫 Silent Aim: Выкл", function()
    states.silentAim = not states.silentAim
    -- Реализация зависит от игры
end)

createSlider(CombatContent, "⚔️ Kill Aura Range", 10, 50, 20, function(val)
    states.killAuraRange = val
end)

createAnimatedButton(CombatContent, "⚔️ Kill Aura: Выкл", function()
    states.killAura = not states.killAura
    if states.killAura then
        states.killAuraConnection = RunService.Heartbeat:Connect(function()
            if not hrp or not hrp.Parent then return end
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= player and p.Character then
                    local targetHRP = p.Character:FindFirstChild("HumanoidRootPart")
                    local targetHum = p.Character:FindFirstChild("Humanoid")
                    if targetHRP and targetHum then
                        local distance = (targetHRP.Position - hrp.Position).Magnitude
                        if distance < states.killAuraRange then
                            targetHum.Health = 0
                        end
                    end
                end
            end
        end)
    else
        if states.killAuraConnection then states.killAuraConnection:Disconnect() end
    end
end)

createAnimatedButton(CombatContent, "🛡 Режим Бога", function()
    if hum and hum.Parent then
        hum.MaxHealth = math.huge
        hum.Health = math.huge
    end
end)

createAnimatedButton(CombatContent, "🔄 Auto Parry: Выкл", function()
    states.autoParry = not states.autoParry
    -- Реализация зависит от игры
end)
createAnimatedButton(CombatContent, "🔁 Spin Bot: Выкл", function()
    states.spinBot = not states.spinBot
    if states.spinBot then
        local spinSpeed = 20
        states.spinConnection = RunService.Heartbeat:Connect(function()
            if hrp and hrp.Parent then
                hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(spinSpeed), 0)
            end
        end)
    else
        if states.spinConnection then states.spinConnection:Disconnect() end
    end
end)

createSlider(CombatContent, "💊 Auto Heal at", 10, 90, 50, function(val)
    states.autoHealThreshold = val
end)

createAnimatedButton(CombatContent, "💊 Auto Heal: Выкл", function()
    states.autoHeal = not states.autoHeal
    if states.autoHeal then
        states.autoHealConnection = RunService.Heartbeat:Connect(function()
            if hum and hum.Parent and hum.Health < states.autoHealThreshold then
                hum.Health = hum.MaxHealth
            end
        end)
    else
        if states.autoHealConnection then states.autoHealConnection:Disconnect() end
    end
end)

CombatContent.CanvasSize = UDim2.new(0, 0, 0, #CombatContent:GetChildren() * 70)

-- ===== EXPLOIT TAB =====
local ExploitContent = tabContents["Exploit"]

createAnimatedButton(ExploitContent, "👁 ESP: Выкл", function()
    states.esp = not states.esp
    if states.esp then
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character then
                local hrp = p.Character:FindFirstChild("HumanoidRootPart")
                if hrp then
                    local bb = Instance.new("BillboardGui", hrp)
                    bb.AlwaysOnTop = true
                    bb.Size = UDim2.new(0, 100, 0, 50)
                    bb.StudsOffset = Vector3.new(0, 3, 0)
                    
                    local frame = Instance.new("Frame", bb)
                    frame.Size = UDim2.new(1, 0, 1, 0)
                    frame.BackgroundTransparency = 0.7
                    frame.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
                    
                    local name = Instance.new("TextLabel", frame)
                    name.Size = UDim2.new(1, 0, 0.5, 0)
                    name.BackgroundTransparency = 1
                    name.Text = p.Name
                    name.TextColor3 = Color3.fromRGB(255, 255, 255)
                    name.TextScaled = true
                    
                    table.insert(states.espObjects, {player = p, gui = bb})
                end
            end
        end
    else
        for _, obj in pairs(states.espObjects) do
            if obj.gui then obj.gui:Destroy() end
        end
        states.espObjects = {}
    end
end)

createAnimatedButton(ExploitContent, "📍 Tracers: Выкл", function()
    states.tracers = not states.tracers
    if states.tracers then
        states.tracerConnection = RunService.RenderStepped:Connect(function()
            for _, obj in pairs(states.tracerObjects) do obj:Remove() end
            states.tracerObjects = {}
            
            local cam = workspace.CurrentCamera
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local line = Drawing.new("Line")
                    line.Visible = true
                    line.From = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y)
                    local pos, onScreen = cam:WorldToViewportPoint(p.Character.HumanoidRootPart.Position)
                    line.To = Vector2.new(pos.X, pos.Y)
                    line.Color = Color3.fromRGB(255, 0, 0)
                    line.Thickness = 2
                    table.insert(states.tracerObjects, line)
                end
            end
        end)
    else
        if states.tracerConnection then states.tracerConnection:Disconnect() end
        for _, obj in pairs(states.tracerObjects) do obj:Remove() end
        states.tracerObjects = {}
    end
end)
createAnimatedButton(ExploitContent, "🔍 X-Ray: Выкл", function()
    states.xray = not states.xray
    if states.xray then
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") and not obj.Parent:FindFirstChild("Humanoid") then
                obj.Transparency = 0.8
                table.insert(states.xrayParts, {part = obj, original = obj.Transparency})
            end
        end
    else
        for _, data in pairs(states.xrayParts) do
            if data.part then data.part.Transparency = data.original end
        end
        states.xrayParts = {}
    end
end)

createAnimatedButton(ExploitContent, "🎨 Chams: Выкл", function()
    states.chams = not states.chams
    if states.chams then
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character then
                for _, part in pairs(p.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        local highlight = Instance.new("Highlight", part)
                        highlight.FillColor = Color3.fromRGB(255, 0, 0)
                        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                        highlight.FillTransparency = 0.5
                        table.insert(states.chamsObjects, highlight)
                    end
                end
            end
        end
    else
        for _, obj in pairs(states.chamsObjects) do obj:Destroy() end
        states.chamsObjects = {}
    end
end)

createAnimatedButton(ExploitContent, "🧲 Притянуть всех", function()
    if not hrp or not hrp.Parent then return end
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= player and p.Character then
            local targetHRP = p.Character:FindFirstChild("HumanoidRootPart")
            if targetHRP then targetHRP.CFrame = hrp.CFrame end
        end
    end
end)

createAnimatedButton(ExploitContent, "🔥 Убить всех на сервере", function()
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= player and p.Character then
            local targetHum = p.Character:FindFirstChild("Humanoid")
            if targetHum then targetHum.Health = 0 end
        end
    end
end)

createAnimatedButton(ExploitContent, "⚡️ Speed Hack: Выкл", function()
    states.speedHack = not states.speedHack
    if states.speedHack and hum then
        states.originalSpeed = hum.WalkSpeed
        hum.WalkSpeed = 100
    else
        if hum then hum.WalkSpeed = states.originalSpeed end
    end
end)

createAnimatedButton(ExploitContent, "🔫 Rapid Fire: Выкл", function()
    states.rapidFire = not states.rapidFire
    -- Реализация зависит от игры
end)

createAnimatedButton(ExploitContent, "♾️ Infinite Ammo: Выкл", function()
    states.infiniteAmmo = not states.infiniteAmmo
    -- Реализация зависит от игры
end)

ExploitContent.CanvasSize = UDim2.new(0, 0, 0, #ExploitContent:GetChildren() * 70)

-- ===== MISC TAB =====
local MiscContent = tabContents["Misc"]

local BroadcastInput = createInstance("TextBox", {
    Parent = MiscContent, BackgroundColor3 = Color3.fromRGB(35, 35, 45),
    Size = UDim2.new(1, 0, 0, 50), Font = Enum.Font.Gotham,
    PlaceholderText = "Введите сообщение для broadcast...",
    Text = "", TextColor3 = Color3.fromRGB(255, 255, 255),
    TextSize = 14, ZIndex = 5, ClearTextOnFocus = false
})
createInstance("UICorner", {CornerRadius = UDim.new(0, 10), Parent = BroadcastInput})
createAnimatedButton(MiscContent, "📡 Broadcast Message", function()
    local msg = BroadcastInput.Text
    if msg ~= "" then
        -- Попытка отправить через ReplicatedStorage
        pcall(function()
            for _, remote in pairs(ReplicatedStorage:GetDescendants()) do
                if remote:IsA("RemoteEvent") and remote.Name:lower():find("chat") or remote.Name:lower():find("message") then
                    remote:FireServer(msg)
                end
            end
        end)
        
        -- Альтернативный метод через чат
        pcall(function()
            game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(msg)
        end)
        
        BroadcastInput.Text = ""
        warn("Broadcast отправлен: " .. msg)
    end
end)

createAnimatedButton(MiscContent, "🎥 FOV Changer", function()
    workspace.CurrentCamera.FieldOfView = 120
end)

createAnimatedButton(MiscContent, "🌙 Fullbright", function()
    local lighting = game:GetService("Lighting")
    lighting.Brightness = 2
    lighting.ClockTime = 14
    lighting.FogEnd = 100000
    lighting.GlobalShadows = false
    lighting.OutdoorAmbient = Color3.fromRGB(128, 128, 128)
end)

createAnimatedButton(MiscContent, "🔊 Remove Sounds", function()
    for _, sound in pairs(workspace:GetDescendants()) do
        if sound:IsA("Sound") then
            sound:Stop()
            sound:Destroy()
        end
    end
end)

createAnimatedButton(MiscContent, "💨 Remove Fog", function()
    local lighting = game:GetService("Lighting")
    lighting.FogEnd = 100000
    for _, v in pairs(lighting:GetChildren()) do
        if v:IsA("Atmosphere") then v:Destroy() end
    end
end)

createAnimatedButton(MiscContent, "🚫 Remove Textures", function()
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Decal") or obj:IsA("Texture") then
            obj:Destroy()
        end
    end
end)

createAnimatedButton(MiscContent, "📊 Show FPS", function()
    local FPSLabel = createInstance("TextLabel", {
        Parent = ScreenGui, BackgroundTransparency = 1,
        Position = UDim2.new(0, 10, 0, 10), Size = UDim2.new(0, 200, 0, 50),
        Font = Enum.Font.GothamBold, TextColor3 = Color3.fromRGB(0, 255, 0),
        TextSize = 24, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 10
    })
    
    local lastTime = tick()
    local frames = 0
    RunService.RenderStepped:Connect(function()
        frames = frames + 1
        if tick() - lastTime >= 1 then
            FPSLabel.Text = "FPS: " .. frames
            frames = 0
            lastTime = tick()
        end
    end)
end)

createAnimatedButton(MiscContent, "🎯 Teleport to Random Player", function()
    local players = game.Players:GetPlayers()
    local randomPlayer = players[math.random(1, #players)]
    if randomPlayer and randomPlayer ~= player and randomPlayer.Character then
        local targetHRP = randomPlayer.Character:FindFirstChild("HumanoidRootPart")
        if targetHRP and hrp then
            hrp.CFrame = targetHRP.CFrame
        end
    end
end)

createAnimatedButton(MiscContent, "🔄 Respawn Character", function()
    if player.Character then
        player.Character:BreakJoints()
    end
end)

MiscContent.CanvasSize = UDim2.new(0, 0, 0, #MiscContent:GetChildren() * 70)

-- ===== SETTINGS TAB =====
local SettingsContent = tabContents["Settings"]

local InfoLabel = createInstance("TextLabel", {
    Parent = SettingsContent, BackgroundTransparency = 1,
    Size = UDim2.new(1, 0, 0, 100), Font = Enum.Font.Gotham,
    Text = "ARENA BLOX V3.0 ULTIMATE\n\nГорячие клавиши:\nK - Открыть/закрыть меню\nE/Q - Вверх/вниз при полёте\n\nСоздано для максимального читерства!",
    TextColor3 = Color3.fromRGB(150, 150, 170), TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
    ZIndex = 5, TextWrapped = true
})
createAnimatedButton(SettingsContent, "🛡 Anti-Kick: Вкл", function()
    states.antiKick = not states.antiKick
    if states.antiKick then
        local mt = getrawmetatable(game)
        local oldNamecall = mt.__namecall
        setreadonly(mt, false)
        mt.__namecall = newcclosure(function(self, ...)
            local method = getnamecallmethod()
            if method == "Kick" then
                return
            end
            return oldNamecall(self, ...)
        end)
        setreadonly(mt, true)
    end
end)

createAnimatedButton(SettingsContent, "🔄 Reset All Settings", function()
    if hum and hum.Parent then
        hum.WalkSpeed = 16
        hum.JumpPower = 50
        hum.MaxHealth = 100
        hum.Health = 100
    end
    
    workspace.CurrentCamera.FieldOfView = states.originalFOV
    
    for key, value in pairs(states) do
        if type(value) == "boolean" then
            states[key] = false
        end
    end
    
    warn("Все настройки сброшены!")
end)

createAnimatedButton(SettingsContent, "💾 Save Config", function()
    writefile("ArenaBloxV3_Config.json", game:GetService("HttpService"):JSONEncode(states))
    warn("Конфигурация сохранена!")
end)

createAnimatedButton(SettingsContent, "📂 Load Config", function()
    if isfile("ArenaBloxV3_Config.json") then
        local config = game:GetService("HttpService"):JSONDecode(readfile("ArenaBloxV3_Config.json"))
        for key, value in pairs(config) do
            if states[key] ~= nil then states[key] = value end
        end
        warn("Конфигурация загружена!")
    end
end)

createAnimatedButton(SettingsContent, "❌ Destroy Script", function()
    for _, connection in pairs(states) do
        if type(connection) == "userdata" and connection.Disconnect then
            pcall(function() connection:Disconnect() end)
        end
    end
    
    if hum and hum.Parent then
        hum.WalkSpeed = 16
        hum.MaxHealth = 100
        hum.Health = 100
    end
    
    ScreenGui:Destroy()
    warn("Скрипт полностью удалён!")
end)

SettingsContent.CanvasSize = UDim2.new(0, 0, 0, #SettingsContent:GetChildren() * 70)

-- ===== ФУНКЦИИ УПРАВЛЕНИЯ =====

CloseButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    BackgroundBlur.Visible = false
end)

MinimizeButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    BackgroundBlur.Visible = false
end)

local function switchTab(tabName)
    for name, btn in pairs(tabButtons) do
        btn.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
        btn.TextColor3 = Color3.fromRGB(150, 150, 170)
        tabContents[name].Visible = false
    end
    
    tabButtons[tabName].BackgroundColor3 = Color3.fromRGB(100, 60, 255)
    tabButtons[tabName].TextColor3 = Color3.fromRGB(255, 255, 255)
    tabContents[tabName].Visible = true
end

for name, btn in pairs(tabButtons) do
    btn.MouseButton1Click:Connect(function()
        switchTab(name)
    end)
end

switchTab("Teleports")

-- Горячая клавиша K
UserInputService.InputBegan:Connect(function(input, processed)
    if not processed and input.KeyCode == Enum.KeyCode.K then
        MainFrame.Visible = not MainFrame.Visible
        BackgroundBlur.Visible = not BackgroundBlur.Visible
    end
end)

-- Обработка смены персонажа
player.CharacterAdded:Connect(function(newChar)
    char = newChar
    hrp = char:WaitForChild("HumanoidRootPart")
    hum = char:WaitForChild("Humanoid")
    
    states.invisible = false
    
    if states.noclip and states.noclipConnection then
        states.noclipConnection:Disconnect()
        states.noclipConnection = RunService.Stepped:Connect(function()
            if char and char.Parent then
                for _, part in pairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then part.CanCollide = false end
                end
            end
        end)
    end
end)

warn("Arena Blox V3.0 Ultimate загружен! Нажмите K для открытия меню!")
warn("Все функции активны. Используйте с умом!")
