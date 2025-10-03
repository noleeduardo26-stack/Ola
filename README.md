local Players = local:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local RunService = game:GetService("RunService")

-- Crear GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "EdxzHub"
ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.Size = UDim2.new(0, 300, 0, 250)
MainFrame.Position = UDim2.new(0.35,0,0.3,0)
MainFrame.BackgroundTransparency = 0.4
MainFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
MainFrame.Active = true
MainFrame.Draggable = true

-- Borde Rainbow
local UIStroke = Instance.new("UIStroke")
UIStroke.Parent = MainFrame
UIStroke.Thickness = 3

RunService.RenderStepped:Connect(function()
    local t = tick() % 5 / 5
    UIStroke.Color = Color3.fromHSV(t,1,1)
end)

-- Esquinas redondeadas
local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0,10)
UICorner.Parent = MainFrame

-- Título
local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.Size = UDim2.new(1,0,0,40)
Title.BackgroundTransparency = 1
Title.Text = "Edxz Hub"
Title.TextColor3 = Color3.fromRGB(200,200,200)
Title.TextSize = 20
Title.Font = Enum.Font.SourceSansBold

-- Botones de cerrar y minimizar
local CloseButton = Instance.new("TextButton")
CloseButton.Parent = MainFrame
CloseButton.Size = UDim2.new(0,30,0,30)
CloseButton.Position = UDim2.new(1,-35,0,5)
CloseButton.Text = "✖"
CloseButton.TextColor3 = Color3.fromRGB(255,0,0)
CloseButton.BackgroundTransparency = 1
CloseButton.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local MinButton = Instance.new("TextButton")
MinButton.Parent = MainFrame
MinButton.Size = UDim2.new(0,30,0,30)
MinButton.Position = UDim2.new(1,-70,0,5)
MinButton.Text = "–"
MinButton.TextColor3 = Color3.fromRGB(255,255,0)
MinButton.BackgroundTransparency = 1
local minimized = false
MinButton.MouseButton1Click:Connect(function()
    minimized = not minimized
    for _,child in pairs(MainFrame:GetChildren()) do
        if child:IsA("TextButton") and child ~= CloseButton and child ~= MinButton then
            child.Visible = not minimized
        end
    end
end)

-- Función para crear botones con animación
local function newButton(name,pos,callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0,220,0,40)
    b.Position = UDim2.new(0.13,0,pos,0)
    b.BackgroundColor3 = Color3.fromRGB(100,100,100)
    b.Text = name
    b.TextColor3 = Color3.fromRGB(255,255,255)
    b.Font = Enum.Font.SourceSansBold
    b.TextSize = 18
    b.Parent = MainFrame

    -- Animación hover
    b.MouseEnter:Connect(function()
        b:TweenSize(UDim2.new(0,230,0,45),"Out","Quad",0.1,true)
    end)
    b.MouseLeave:Connect(function()
        b:TweenSize(UDim2.new(0,220,0,40),"Out","Quad",0.1,true)
    end)

    b.MouseButton1Click:Connect(callback)
end

-- ===== OPCIÓN 1: ESP RAINBOW =====
local espEnabled = false
local rainbowConnection

local function toggleESP()
    espEnabled = not espEnabled
    if espEnabled then
        rainbowConnection = RunService.RenderStepped:Connect(function()
            local t = tick() % 5 / 5
            local rainbow = Color3.fromHSV(t,1,1)
            for _,plr in pairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer and plr.Character then
                    -- Outline del cuerpo
                    local highlight = plr.Character:FindFirstChild("EdxzESP") or Instance.new("Highlight")
                    highlight.Name = "EdxzESP"
                    highlight.FillTransparency = 1
                    highlight.OutlineColor = rainbow
                    highlight.Parent = plr.Character

                    -- Nombre con outline
                    if not plr.Character:FindFirstChild("EdxzBillboard") then
                        local billboard = Instance.new("BillboardGui")
                        billboard.Name = "EdxzBillboard"
                        billboard.Adornee = plr.Character:WaitForChild("Head")
                        billboard.Size = UDim2.new(0,200,0,50)
                        billboard.AlwaysOnTop = true
                        billboard.Parent = plr.Character
                        local text = Instance.new("TextLabel", billboard)
                        text.Size = UDim2.new(1,0,1,0)
                        text.BackgroundTransparency = 1
                        text.Text = plr.Name
                        text.Font = Enum.Font.SourceSansBold
                        text.TextSize = 18
                        text.TextColor3 = rainbow
                    else
                        local text = plr.Character.EdzxBillboard.TextLabel
                        text.TextColor3 = rainbow
                    end
                end
            end
        end)
    else
        if rainbowConnection then rainbowConnection:Disconnect() end
        for _,plr in pairs(Players:GetPlayers()) do
            if plr.Character then
                local h = plr.Character:FindFirstChild("EdxzESP")
                if h then h:Destroy() end
                local bb = plr.Character:FindFirstChild("EdxzBillboard")
                if bb then bb:Destroy() end
            end
        end
    end
end

-- ===== OPCIÓN 2: HITBOX =====
local hitboxEnabled = false
local hitboxSize = 5

local function isVisible(targetPart)
    local cam = workspace.CurrentCamera
    local ray = Ray.new(cam.CFrame.Position, (targetPart.Position - cam.CFrame.Position).Unit * 9999)
    local part,hit = workspace:FindPartOnRay(ray, LocalPlayer.Character, false, true)
    return (part and part:IsDescendantOf(targetPart.Parent))
end

local function toggleHitbox()
    hitboxEnabled = not hitboxEnabled
end

Mouse.Button1Down:Connect(function()
    if hitboxEnabled then
        local nearest = nil
        local dist = math.huge
        for _,plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = plr.Character.HumanoidRootPart
                local screenPos, visible = workspace.CurrentCamera:WorldToViewportPoint(hrp.Position)
                if visible and isVisible(hrp) then
                    local mouseDist = (Vector2.new(Mouse.X,Mouse.Y) - Vector2.new(screenPos.X,screenPos.Y)).Magnitude
                    if mouseDist < dist and mouseDist < hitboxSize * 10 then
                        dist = mouseDist
                        nearest = hrp
                    end
                end
            end
        end
        if nearest then
            Mouse.Target = nearest
        end
    end
end)

-- Botones principales
newButton("ESP Player Rainbow",0.3,toggleESP)
newButton("Hitbox Aimbot",0.55,toggleHitbox)

-- Botones manipular hitbox
newButton("➕ Aumentar Hitbox",0.8,function()
    hitboxSize = math.clamp(hitboxSize + 2, 2, 30)
end)
newButton("➖ Reducir Hitbox",0.9,function()
    hitboxSize = math.clamp(hitboxSize - 2, 2, 30)
end)
