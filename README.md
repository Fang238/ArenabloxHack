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
-- GUI Initialization
local ScreenGui = Instance.new("ScreenGui")
local BackgroundBlur = Instance.new("Frame")
local MainFrame = Instance.new("Frame")
local GradientOverlay = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local Subtitle = Instance.new("TextLabel")
local CloseButton = Instance.new("TextButton")
local TabContainer = Instance.new("Frame")
local TeleportsTab = Instance.new("TextButton")
local LocalPlayerTab = Instance.new("TextButton")
local TargetTab = Instance.new("TextButton")
local SettingsTab = Instance.new("TextButton")
local ContentFrame = Instance.new("Frame")
ScreenGui.Parent = player:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Name = "ArenaBloxScript"
BackgroundBlur.Parent = ScreenGui
BackgroundBlur.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
BackgroundBlur.BackgroundTransparency = 0.3
BackgroundBlur.BorderSizePixel = 0
BackgroundBlur.Size = UDim2.new(1, 0, 1, 0)
BackgroundBlur.Visible = true
BackgroundBlur.ZIndex = 1
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.5, -240, 0.5, -280)
MainFrame.Size = UDim2.new(0, 480, 0, 560)
MainFrame.Visible = true
MainFrame.ClipsDescendants = false
MainFrame.ZIndex = 2
local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 16)
MainCorner.Parent = MainFrame
local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(100, 60, 255)
MainStroke.Thickness = 2
MainStroke.Transparency = 0.5
MainStroke.Parent = MainFrame
GradientOverlay.Parent = MainFrame
GradientOverlay.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
GradientOverlay.BackgroundTransparency = 0.95
GradientOverlay.BorderSizePixel = 0
GradientOverlay.Size = UDim2.new(1, 0, 0, 100)
GradientOverlay.ZIndex = 3
local GradientColor = Instance.new("UIGradient")
GradientColor.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(138, 43, 226)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 191, 255))
}
GradientColor.Rotation = 45
GradientColor.Parent = GradientOverlay
Title.Parent = MainFrame
Title.BackgroundTransparency = 1
Title.Position = UDim2.new(0, 20, 0, 20)
Title.Size = UDim2.new(1, -80, 0, 35)
Title.Font = Enum.Font.GothamBold
Title.Text = "ARENA BLOX"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 24
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 4
Subtitle.Parent = MainFrame
Subtitle.BackgroundTransparency = 1
Subtitle.Position = UDim2.new(0, 20, 0, 50)
Subtitle.Size = UDim2.new(1, -80, 0, 20)
Subtitle.Font = Enum.Font.Gotham
Subtitle.Text = "Premium Script Hub"
Subtitle.TextColor3 = Color3.fromRGB(150, 150, 170)
Subtitle.TextSize = 12
Subtitle.TextXAlignment = Enum.TextXAlignment.Left
Subtitle.ZIndex = 4
CloseButton.Parent = MainFrame
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 60, 80)
CloseButton.BorderSizePixel = 0
CloseButton.Position = UDim2.new(1, -50, 0, 20)
CloseButton.Size = UDim2.new(0, 35, 0, 35)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.Text = "✕"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 18
CloseButton.ZIndex = 5
local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseButton
CloseButton.MouseEnter:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 80, 100)}):Play()
end)
CloseButton.MouseLeave:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 60, 80)}):Play()
end)
TabContainer.Parent = MainFrame
TabContainer.BackgroundTransparency = 1
TabContainer.Position = UDim2.new(0, 20, 0, 90)
TabContainer.Size = UDim2.new(1, -40, 0, 45)
TabContainer.ZIndex = 3
local function createTab(tab, text, position)
    tab.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
    tab.BorderSizePixel = 0
    tab.Position = position
    tab.Size = UDim2.new(0.235, 0, 1, 0)
    tab.Font = Enum.Font.GothamBold
    tab.Text = text
    tab.TextColor3 = Color3.fromRGB(150, 150, 170)
    tab.TextSize = 12
    tab.ZIndex = 4
   
    local TabCorner = Instance.new("UICorner")
    TabCorner.CornerRadius = UDim.new(0, 10)
    TabCorner.Parent = tab
   
    local TabStroke = Instance.new("UIStroke")
    TabStroke.Color = Color3.fromRGB(60, 60, 80)
    TabStroke.Thickness = 1
    TabStroke.Transparency = 0.7
    TabStroke.Parent = tab
end
createTab(TeleportsTab, "Teleports", UDim2.new(0, 0, 0, 0))
TeleportsTab.Parent = TabContainer
createTab(LocalPlayerTab, "LocalPlayer", UDim2.new(0.255, 0, 0, 0))
LocalPlayerTab.Parent = TabContainer
createTab(TargetTab, "Target", UDim2.new(0.51, 0, 0, 0))
TargetTab.Parent = TabContainer
createTab(SettingsTab, "Settings", UDim2.new(0.765, 0, 0, 0))
SettingsTab.Parent = TabContainer
ContentFrame.Parent = MainFrame
ContentFrame.BackgroundTransparency = 1
ContentFrame.Position = UDim2.new(0, 20, 0, 150)
ContentFrame.Size = UDim2.new(1, -40, 1, -170)
ContentFrame.ZIndex = 3
-- Teleports Content
local TeleportsContent = Instance.new("ScrollingFrame")
TeleportsContent.Parent = ContentFrame
TeleportsContent.BackgroundTransparency = 1
TeleportsContent.Size = UDim2.new(1, 0, 1, 0)
TeleportsContent.CanvasSize = UDim2.new(0, 0, 0, 0)
TeleportsContent.ScrollBarThickness = 4
TeleportsContent.ScrollBarImageColor3 = Color3.fromRGB(100, 60, 255)
TeleportsContent.BorderSizePixel = 0
TeleportsContent.Visible = true
TeleportsContent.ZIndex = 4
local TeleportsList = Instance.new("UIListLayout")
TeleportsList.Parent = TeleportsContent
TeleportsList.SortOrder = Enum.SortOrder.LayoutOrder
TeleportsList.Padding = UDim.new(0, 12)

local TeleportsPadding = Instance.new("UIPadding")
TeleportsPadding.Parent = TeleportsContent
TeleportsPadding.PaddingLeft = UDim.new(0, 5)
TeleportsPadding.PaddingRight = UDim.new(0, 5)
TeleportsPadding.PaddingTop = UDim.new(0, 5)
TeleportsPadding.PaddingBottom = UDim.new(0, 5)
local function createAnimatedButton(parent, text, yPos)
    local Button = Instance.new("TextButton")
    Button.Parent = parent
    Button.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    Button.BorderSizePixel = 0
    Button.Size = UDim2.new(1, 0, 0, 50)
    Button.Font = Enum.Font.GothamBold
    Button.Text = text
    Button.TextColor3 = Color3.fromRGB(255, 255, 255)
    Button.TextSize = 15
    Button.ZIndex = 5
    Button.AutoButtonColor = false
   
    if yPos then
        Button.Position = UDim2.new(0, 0, 0, yPos)
    end
   
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(0, 12)
    ButtonCorner.Parent = Button
   
    -- Градиент для кнопки
    local ButtonGradient = Instance.new("UIGradient")
    ButtonGradient.Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, Color3.fromRGB(80, 50, 180)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(50, 140, 220))
    }
    ButtonGradient.Rotation = 45
    ButtonGradient.Parent = Button
   
    -- Светящаяся обводка
    local ButtonStroke = Instance.new("UIStroke")
    ButtonStroke.Color = Color3.fromRGB(120, 80, 255)
    ButtonStroke.Thickness = 2
    ButtonStroke.Transparency = 0.5
    ButtonStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    ButtonStroke.Parent = Button
   
    -- Эффект свечения
    local GlowFrame = Instance.new("Frame")
    GlowFrame.Parent = Button
    GlowFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    GlowFrame.BackgroundTransparency = 1
    GlowFrame.BorderSizePixel = 0
    GlowFrame.Size = UDim2.new(1, 0, 1, 0)
    GlowFrame.ZIndex = 6
    
    local GlowCorner = Instance.new("UICorner")
    GlowCorner.CornerRadius = UDim.new(0, 12)
    GlowCorner.Parent = GlowFrame
    
    local GlowGradient = Instance.new("UIGradient")
    GlowGradient.Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, Color3.fromRGB(138, 43, 226)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 191, 255))
    }
    GlowGradient.Rotation = 45
    GlowGradient.Transparency = NumberSequence.new(1)
    GlowGradient.Parent = GlowFrame
   
    Button.MouseEnter:Connect(function()
        ButtonStroke.Transparency = 0.2
        
        -- Анимация градиента свечения
        TweenService:Create(GlowGradient, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Transparency = NumberSequence.new{
                NumberSequenceKeypoint.new(0, 0.7),
                NumberSequenceKeypoint.new(1, 0.7)
            }
        }):Play()
        
        -- Анимация масштаба
        TweenService:Create(Button, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(1, 0, 0, 52)
        }):Play()
        
        -- Вращение градиента
        TweenService:Create(ButtonGradient, TweenInfo.new(0.5, Enum.EasingStyle.Linear), {
            Rotation = ButtonGradient.Rotation + 10
        }):Play()
    end)
   
    Button.MouseLeave:Connect(function()
        ButtonStroke.Transparency = 0.5
        
        TweenService:Create(GlowGradient, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Transparency = NumberSequence.new(1)
        }):Play()
        
        TweenService:Create(Button, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(1, 0, 0, 50)
        }):Play()
    end)
    
    Button.MouseButton1Down:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.1), {
            Size = UDim2.new(1, 0, 0, 48)
        }):Play()
    end)
    
    Button.MouseButton1Up:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.1), {
            Size = UDim2.new(1, 0, 0, 52)
        }):Play()
    end)
   
    return Button
end
local buttonCount = 0
for name, cframe in pairs(teleportLocations) do
    local Button = createAnimatedButton(TeleportsContent, name)
   
    Button.MouseButton1Click:Connect(function()
        if char and hrp and hrp.Parent then
            hrp.CFrame = cframe
        end
    end)
   
    buttonCount = buttonCount + 1
end
TeleportsContent.CanvasSize = UDim2.new(0, 0, 0, buttonCount * 62 + 10)
-- LocalPlayer Content
local LocalPlayerContent = Instance.new("ScrollingFrame")
LocalPlayerContent.Parent = ContentFrame
LocalPlayerContent.BackgroundTransparency = 1
LocalPlayerContent.Size = UDim2.new(1, 0, 1, 0)
LocalPlayerContent.CanvasSize = UDim2.new(0, 0, 0, 450)
LocalPlayerContent.ScrollBarThickness = 4
LocalPlayerContent.ScrollBarImageColor3 = Color3.fromRGB(100, 60, 255)
LocalPlayerContent.BorderSizePixel = 0
LocalPlayerContent.Visible = false
LocalPlayerContent.ZIndex = 4
local function createInput(parent, labelText, placeholder, yPos)
    local Container = Instance.new("Frame")
    Container.Parent = parent
    Container.BackgroundTransparency = 1
    Container.Position = UDim2.new(0, 0, 0, yPos)
    Container.Size = UDim2.new(1, 0, 0, 80)
    Container.ZIndex = 5
   
    local Label = Instance.new("TextLabel")
    Label.Parent = Container
    Label.BackgroundTransparency = 1
    Label.Position = UDim2.new(0, 0, 0, 0)
    Label.Size = UDim2.new(1, 0, 0, 25)
    Label.Font = Enum.Font.GothamBold
    Label.Text = labelText
    Label.TextColor3 = Color3.fromRGB(200, 200, 220)
    Label.TextSize = 14
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.ZIndex = 5
   
    local Input = Instance.new("TextBox")
    Input.Parent = Container
    Input.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    Input.BorderSizePixel = 0
    Input.Position = UDim2.new(0, 0, 0, 30)
    Input.Size = UDim2.new(1, 0, 0, 45)
    Input.Font = Enum.Font.Gotham
    Input.PlaceholderText = placeholder
    Input.PlaceholderColor3 = Color3.fromRGB(120, 120, 140)
    Input.Text = ""
    Input.TextColor3 = Color3.fromRGB(255, 255, 255)
    Input.TextSize = 14
    Input.ZIndex = 5
    Input.ClearTextOnFocus = false
   
    local InputCorner = Instance.new("UICorner")
    InputCorner.CornerRadius = UDim.new(0, 10)
    InputCorner.Parent = Input
   
    local InputStroke = Instance.new("UIStroke")
    InputStroke.Color = Color3.fromRGB(100, 60, 255)
    InputStroke.Thickness = 1
    InputStroke.Transparency = 0.7
    InputStroke.Parent = Input
    
    Input.Focused:Connect(function()
        TweenService:Create(InputStroke, TweenInfo.new(0.2), {Transparency = 0.3}):Play()
    end)
    
    Input.FocusLost:Connect(function()
        TweenService:Create(InputStroke, TweenInfo.new(0.2), {Transparency = 0.7}):Play()
    end)
   
    return Input, Container
end
-- LocalPlayer UI Elements
local LocalPlayerList = Instance.new("UIListLayout")
LocalPlayerList.Parent = LocalPlayerContent
LocalPlayerList.SortOrder = Enum.SortOrder.LayoutOrder
LocalPlayerList.Padding = UDim.new(0, 15)

local LocalPlayerPadding = Instance.new("UIPadding")
LocalPlayerPadding.Parent = LocalPlayerContent
LocalPlayerPadding.PaddingLeft = UDim.new(0, 5)
LocalPlayerPadding.PaddingRight = UDim.new(0, 5)
LocalPlayerPadding.PaddingTop = UDim.new(0, 5)
LocalPlayerPadding.PaddingBottom = UDim.new(0, 5)

local SpeedInput, SpeedContainer = createInput(LocalPlayerContent, "⚡ Скорость", "Введите скорость (по умолчанию 35)", 0)
SpeedContainer.LayoutOrder = 1

local SpeedButton = createAnimatedButton(LocalPlayerContent, "Установить скорость")
SpeedButton.LayoutOrder = 2

local HealthInput, HealthContainer = createInput(LocalPlayerContent, "❤️ Здоровье", "Введите HP (по умолчанию 100)", 0)
HealthContainer.LayoutOrder = 3

local HealthButton = createAnimatedButton(LocalPlayerContent, "Установить HP")
HealthButton.LayoutOrder = 4

local isInvisible = false
local InvisButton = createAnimatedButton(LocalPlayerContent, "👻 Невидимость: Выкл")
InvisButton.LayoutOrder = 5

local isNoclip = false
local NoclipButton = createAnimatedButton(LocalPlayerContent, "🚀 NoClip: Выкл")
NoclipButton.LayoutOrder = 6

LocalPlayerContent.CanvasSize = UDim2.new(0, 0, 0, 550)
-- Target Content
local TargetContent = Instance.new("Frame")
TargetContent.Parent = ContentFrame
TargetContent.BackgroundTransparency = 1
TargetContent.Size = UDim2.new(1, 0, 1, 0)
TargetContent.Visible = false
TargetContent.ZIndex = 4
local TargetList = Instance.new("UIListLayout")
TargetList.Parent = TargetContent
TargetList.SortOrder = Enum.SortOrder.LayoutOrder
TargetList.Padding = UDim.new(0, 15)
local TargetInput, TargetContainer = createInput(TargetContent, "🎯 Целевой игрок", "Введите ник игрока", 0)
TargetContainer.LayoutOrder = 1
local TargetButton = createAnimatedButton(TargetContent, "Телепорт к игроку")
TargetButton.LayoutOrder = 2
-- Settings Content
local SettingsContent = Instance.new("Frame")
SettingsContent.Parent = ContentFrame
SettingsContent.BackgroundTransparency = 1
SettingsContent.Size = UDim2.new(1, 0, 1, 0)
SettingsContent.Visible = false
SettingsContent.ZIndex = 4
local SettingsList = Instance.new("UIListLayout")
SettingsList.Parent = SettingsContent
SettingsList.SortOrder = Enum.SortOrder.LayoutOrder
SettingsList.Padding = UDim.new(0, 15)
local SettingsTitle = Instance.new("TextLabel")
SettingsTitle.Parent = SettingsContent
SettingsTitle.BackgroundTransparency = 1
SettingsTitle.Size = UDim2.new(1, 0, 0, 40)
SettingsTitle.Font = Enum.Font.GothamBold
SettingsTitle.Text = "⚙️ Настройки скрипта"
SettingsTitle.TextColor3 = Color3.fromRGB(200, 200, 220)
SettingsTitle.TextSize = 18
SettingsTitle.TextXAlignment = Enum.TextXAlignment.Left
SettingsTitle.ZIndex = 5
SettingsTitle.LayoutOrder = 1
local InfoLabel = Instance.new("TextLabel")
InfoLabel.Parent = SettingsContent
InfoLabel.BackgroundTransparency = 1
InfoLabel.Size = UDim2.new(1, 0, 0, 60)
InfoLabel.Font = Enum.Font.Gotham
InfoLabel.Text = "Версия: 1.0\nСоздано для Arena Blox\nНажмите K для открытия/закрытия"
InfoLabel.TextColor3 = Color3.fromRGB(150, 150, 170)
InfoLabel.TextSize = 13
InfoLabel.TextXAlignment = Enum.TextXAlignment.Left
InfoLabel.TextYAlignment = Enum.TextYAlignment.Top
InfoLabel.ZIndex = 5
InfoLabel.LayoutOrder = 2
local ResetAllButton = createAnimatedButton(SettingsContent, "🔄 Сбросить все настройки")
ResetAllButton.LayoutOrder = 3
local DestroyScriptButton = Instance.new("TextButton")
DestroyScriptButton.Parent = SettingsContent
DestroyScriptButton.BackgroundColor3 = Color3.fromRGB(60, 30, 35)
DestroyScriptButton.BorderSizePixel = 0
DestroyScriptButton.Size = UDim2.new(1, 0, 0, 50)
DestroyScriptButton.Font = Enum.Font.GothamBold
DestroyScriptButton.Text = "❌ Полностью удалить скрипт"
DestroyScriptButton.TextColor3 = Color3.fromRGB(255, 255, 255)
DestroyScriptButton.TextSize = 15
DestroyScriptButton.ZIndex = 5
DestroyScriptButton.LayoutOrder = 4
DestroyScriptButton.AutoButtonColor = false
local DestroyCorner = Instance.new("UICorner")
DestroyCorner.CornerRadius = UDim.new(0, 12)
DestroyCorner.Parent = DestroyScriptButton
-- Градиент для кнопки удаления
local DestroyGradient = Instance.new("UIGradient")
DestroyGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(180, 50, 80)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(220, 50, 100))
}
DestroyGradient.Rotation = 45
DestroyGradient.Parent = DestroyScriptButton
local DestroyStroke = Instance.new("UIStroke")
DestroyStroke.Color = Color3.fromRGB(255, 80, 120)
DestroyStroke.Thickness = 2
DestroyStroke.Transparency = 0.5
DestroyStroke.Parent = DestroyScriptButton
DestroyScriptButton.MouseEnter:Connect(function()
    DestroyStroke.Transparency = 0.2
    TweenService:Create(DestroyScriptButton, TweenInfo.new(0.2), {Size = UDim2.new(1, 5, 0, 52)}):Play()
    TweenService:Create(DestroyGradient, TweenInfo.new(0.5), {Rotation = DestroyGradient.Rotation + 10}):Play()
end)
DestroyScriptButton.MouseLeave:Connect(function()
    DestroyStroke.Transparency = 0.5
    TweenService:Create(DestroyScriptButton, TweenInfo.new(0.2), {Size = UDim2.new(1, 0, 0, 50)}):Play()
end)
DestroyScriptButton.MouseButton1Down:Connect(function()
    TweenService:Create(DestroyScriptButton, TweenInfo.new(0.1), {Size = UDim2.new(1, 2, 0, 48)}):Play()
end)
DestroyScriptButton.MouseButton1Up:Connect(function()
    TweenService:Create(DestroyScriptButton, TweenInfo.new(0.1), {Size = UDim2.new(1, 5, 0, 52)}):Play()
end)
local WarningLabel = Instance.new("TextLabel")
WarningLabel.Parent = SettingsContent
WarningLabel.BackgroundTransparency = 1
WarningLabel.Size = UDim2.new(1, 0, 0, 40)
WarningLabel.Font = Enum.Font.GothamBold
WarningLabel.Text = "⚠️ Это действие нельзя отменить!"
WarningLabel.TextColor3 = Color3.fromRGB(255, 180, 80)
WarningLabel.TextSize = 12
WarningLabel.ZIndex = 5
WarningLabel.LayoutOrder = 5
-- Button Functionality
SpeedButton.MouseButton1Click:Connect(function()
    local speed = tonumber(SpeedInput.Text)
    if speed and hum and hum.Parent then
        hum.WalkSpeed = speed
        SpeedInput.Text = ""
    elseif SpeedInput.Text == "" and hum and hum.Parent then
        hum.WalkSpeed = 35
    end
end)
HealthButton.MouseButton1Click:Connect(function()
    local health = tonumber(HealthInput.Text)
    if health and hum and hum.Parent then
        hum.MaxHealth = health
        hum.Health = health
        HealthInput.Text = ""
    end
end)
InvisButton.MouseButton1Click:Connect(function()
    if not char or not char.Parent then return end
   
    isInvisible = not isInvisible
    if isInvisible then
        InvisButton.Text = "👻 Невидимость: Вкл"
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                part.Transparency = 1
            elseif part:IsA("Decal") then
                part.Transparency = 1
            end
        end
        if char:FindFirstChild("Head") then
            local face = char.Head:FindFirstChild("face")
            if face then face.Transparency = 1 end
        end
    else
        InvisButton.Text = "👻 Невидимость: Выкл"
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                part.Transparency = 0
            elseif part:IsA("Decal") then
                part.Transparency = 0
            end
        end
        if char:FindFirstChild("Head") then
            local face = char.Head:FindFirstChild("face")
            if face then face.Transparency = 0 end
        end
    end
end)
local noclipConnection
NoclipButton.MouseButton1Click:Connect(function()
    isNoclip = not isNoclip
    if isNoclip then
        NoclipButton.Text = "🚀 NoClip: Вкл"
       
        noclipConnection = RunService.Stepped:Connect(function()
            if char and char.Parent then
                for _, part in pairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
    else
        NoclipButton.Text = "🚀 NoClip: Выкл"
       
        if noclipConnection then
            noclipConnection:Disconnect()
            noclipConnection = nil
        end
       
        if char and char.Parent then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                    part.CanCollide = true
                end
            end
        end
    end
end)
TargetButton.MouseButton1Click:Connect(function()
    local targetName = TargetInput.Text
    if targetName ~= "" then
        local targetPlayer = game.Players:FindFirstChild(targetName)
        if targetPlayer and targetPlayer.Character then
            local targetHRP = targetPlayer.Character:FindFirstChild("HumanoidRootPart")
            if targetHRP and hrp and hrp.Parent then
                hrp.CFrame = targetHRP.CFrame
                TargetInput.Text = ""
            end
        end
    end
end)
ResetAllButton.MouseButton1Click:Connect(function()
    if hum and hum.Parent then
        hum.WalkSpeed = 16
        hum.MaxHealth = 100
        hum.Health = 100
    end
   
    if isInvisible and char and char.Parent then
        isInvisible = false
        InvisButton.Text = "👻 Невидимость: Выкл"
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                part.Transparency = 0
            elseif part:IsA("Decal") then
                part.Transparency = 0
            end
        end
    end
   
    if isNoclip then
        isNoclip = false
        NoclipButton.Text = "🚀 NoClip: Выкл"
        if noclipConnection then
            noclipConnection:Disconnect()
            noclipConnection = nil
        end
        if char and char.Parent then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                    part.CanCollide = true
                end
            end
        end
    end
   
    SpeedInput.Text = ""
    HealthInput.Text = ""
    TargetInput.Text = ""
end)
DestroyScriptButton.MouseButton1Click:Connect(function()
    if noclipConnection then
        noclipConnection:Disconnect()
    end
   
    if hum and hum.Parent then
        hum.WalkSpeed = 16
        hum.MaxHealth = 100
        hum.Health = 100
    end
   
    if char and char.Parent then
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                part.Transparency = 0
                part.CanCollide = true
            elseif part:IsA("Decal") then
                part.Transparency = 0
            end
        end
    end
   
    ScreenGui:Destroy()
end)
CloseButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    BackgroundBlur.Visible = false
end)
-- Tab Switching
local function switchTab(activeTab, activeContent)
    local tabs = {TeleportsTab, LocalPlayerTab, TargetTab, SettingsTab}
    for _, tab in ipairs(tabs) do
        tab.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
        tab.TextColor3 = Color3.fromRGB(150, 150, 170)
    end
   
    activeTab.BackgroundColor3 = Color3.fromRGB(100, 60, 255)
    activeTab.TextColor3 = Color3.fromRGB(255, 255, 255)
   
    TeleportsContent.Visible = false
    LocalPlayerContent.Visible = false
    TargetContent.Visible = false
    SettingsContent.Visible = false
   
    activeContent.Visible = true
end
TeleportsTab.MouseButton1Click:Connect(function()
    switchTab(TeleportsTab, TeleportsContent)
end)
LocalPlayerTab.MouseButton1Click:Connect(function()
    switchTab(LocalPlayerTab, LocalPlayerContent)
end)
TargetTab.MouseButton1Click:Connect(function()
    switchTab(TargetTab, TargetContent)
end)
SettingsTab.MouseButton1Click:Connect(function()
    switchTab(SettingsTab, SettingsContent)
end)
switchTab(TeleportsTab, TeleportsContent)
-- Keyboard Toggle
UserInputService.InputBegan:Connect(function(input, processed)
    if not processed and input.KeyCode == Enum.KeyCode.K then
        MainFrame.Visible = not MainFrame.Visible
        BackgroundBlur.Visible = not BackgroundBlur.Visible
    end
end)
-- Character Reset Handler
player.CharacterAdded:Connect(function(newChar)
    char = newChar
    hrp = char:WaitForChild("HumanoidRootPart")
    hum = char:WaitForChild("Humanoid")
   
    -- Reset states
    isInvisible = false
    InvisButton.Text = "👻 Невидимость: Выкл"
   
    -- Reconnect NoClip if it was enabled
    if isNoclip and noclipConnection then
        noclipConnection:Disconnect()
        noclipConnection = RunService.Stepped:Connect(function()
            if char and char.Parent then
                for _, part in pairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
    end
end)
