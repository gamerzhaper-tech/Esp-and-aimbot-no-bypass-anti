-- LocalScript in StarterPlayerScripts
---------------------------------------------------------------------
-- SERVICES
---------------------------------------------------------------------
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera

---------------------------------------------------------------------
-- TOGGLE STATES
---------------------------------------------------------------------
local espEnabled = false
local aimbotEnabled = false

---------------------------------------------------------------------
-- GUI CREATION (MENU)
---------------------------------------------------------------------
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Menu"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local Frame = Instance.new("Frame")
Frame.Parent = ScreenGui
Frame.Size = UDim2.new(0, 260, 0, 240)
Frame.Position = UDim2.new(0, 20, 0.3, 0)
Frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Frame.BorderSizePixel = 0

local FrameCorner = Instance.new("UICorner", Frame)
FrameCorner.CornerRadius = UDim.new(0, 10)

local Title = Instance.new("TextLabel")
Title.Parent = Frame
Title.Size = UDim2.new(1, 0, 0, 50)
Title.BackgroundTransparency = 1
Title.Text = "MENU"
Title.Font = Enum.Font.GothamBold
Title.TextScaled = true
Title.TextColor3 = Color3.fromRGB(255, 255, 255)

local Layout = Instance.new("UIListLayout", Frame)
Layout.Padding = UDim.new(0, 10)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
Layout.SortOrder = Enum.SortOrder.LayoutOrder

local function makeToggle(label)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 45)
    btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    btn.Text = label .. ": OFF"
    btn.Font = Enum.Font.GothamBold
    btn.TextScaled = true
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)

    local c = Instance.new("UICorner", btn)
    c.CornerRadius = UDim.new(0, 8)

    btn.Parent = Frame
    return btn
end

local espToggle = makeToggle("ESP")
local aimbotToggle = makeToggle("Aimbot")

---------------------------------------------------------------------
-- ESP (Highlight + NameTag)
---------------------------------------------------------------------
local function addHighlight(character)
    if character:FindFirstChild("ESP_Highlight") then return end

    local h = Instance.new("Highlight")
    h.Name = "ESP_Highlight"
    h.FillColor = Color3.fromRGB(0, 255, 0)
    h.OutlineColor = Color3.fromRGB(255, 255, 255)
    h.FillTransparency = 0.3
    h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    h.Adornee = character
    h.Parent = character
end

local function removeHighlight(character)
    local h = character:FindFirstChild("ESP_Highlight")
    if h then h:Destroy() end
end

local function addNameTag(character, player)
    if character:FindFirstChild("BigNameTag") then return end
    if not character:FindFirstChild("Head") then return end

    local gui = Instance.new("BillboardGui")
    gui.Name = "BigNameTag"
    gui.Size = UDim2.new(0, 200, 0, 50)
    gui.StudsOffset = Vector3.new(0, 3, 0)
    gui.AlwaysOnTop = true
    gui.Adornee = character.Head
    gui.Parent = character

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = player.Name
    label.Font = Enum.Font.GothamBold
    label.TextScaled = true
    label.TextColor3 = Color3.fromRGB(255,255,255)
    label.TextStrokeTransparency = 0
    label.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    label.Parent = gui
end

local function removeNameTag(character)
    local tag = character:FindFirstChild("BigNameTag")
    if tag then tag:Destroy() end
end

local function applyESP(player)
    if player == LocalPlayer then return end

    local function setup(char)
        if espEnabled then
            addHighlight(char)
            addNameTag(char, player)
        end
    end

    if player.Character then setup(player.Character) end
    player.CharacterAdded:Connect(setup)
end

---------------------------------------------------------------------
-- ESP Toggle Logic
---------------------------------------------------------------------
espToggle.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    espToggle.Text = "ESP: " .. (espEnabled and "ON" or "OFF")
    espToggle.BackgroundColor3 = espEnabled and Color3.fromRGB(60, 120, 60) or Color3.fromRGB(40, 40, 40)

    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character then
            if espEnabled then
                addHighlight(p.Character)
                addNameTag(p.Character, p)
            else
                removeHighlight(p.Character)
                removeNameTag(p.Character)
            end
        end
    end
end)

---------------------------------------------------------------------
-- LOCK-ON AIMBOT (Fortnite-style)
---------------------------------------------------------------------
local isHolding = false
local currentTarget = nil

aimbotToggle.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    aimbotToggle.Text = "Aimbot: " .. (aimbotEnabled and "ON" or "OFF")
    aimbotToggle.BackgroundColor3 = aimbotEnabled and Color3.fromRGB(120, 60, 60) or Color3.fromRGB(40, 40, 40)
end)

UserInputService.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        isHolding = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        isHolding = false
        currentTarget = nil
    end
end)

local function getNearestTarget(maxDist)
    local closest = nil
    local best = maxDist

    local function checkChar(char)
        local head = char:FindFirstChild("Head")
        if not head then return end
        local screenPos, visible = Camera:WorldToViewportPoint(head.Position)
        if visible then
            local mouse = UserInputService:GetMouseLocation()
            local dist = (Vector2.new(screenPos.X, screenPos.Y) - mouse).Magnitude
            if dist < best then
                best = dist
                closest = head
            end
        end
    end

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            checkChar(plr.Character)
        end
    end

    if workspace:FindFirstChild("NPCs") then
        for _, npc in ipairs(workspace.NPCs:GetChildren()) do
            checkChar(npc)
        end
    end

    return closest
end

RunService.RenderStepped:Connect(function()
    if not aimbotEnabled then return end
    if not isHolding then return end

    if not currentTarget or not currentTarget.Parent then
        currentTarget = getNearestTarget(250)  -- aim radius
    end
    if not currentTarget then return end

    local targetPos = currentTarget.Position
    local direction = (targetPos - Camera.CFrame.Position).Unit
    local newCFrame = CFrame.lookAt(Camera.CFrame.Position, Camera.CFrame.Position + direction)

    Camera.CFrame = Camera.CFrame:Lerp(newCFrame, 0.15)
end)

---------------------------------------------------------------------
-- INITIALIZE ESP FOR EXISTING PLAYERS
---------------------------------------------------------------------
for _, p in ipairs(Players:GetPlayers()) do
    applyESP(p)
end
Players.PlayerAdded:Connect(applyESP)
