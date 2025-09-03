# GuiRadio
-- GUI no CoreGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "RadioGui"
ScreenGui.Parent = game.CoreGui

-- Fundo do menu
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 0, 0, 0) -- Começa fechado
frame.Position = UDim2.new(0.7, 0, 0.4, 0)
frame.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
frame.BackgroundTransparency = 0.1
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.Parent = ScreenGui

-- Título
local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1, 0, 0, 50)
titulo.Position = UDim2.new(0, 0, 0, 0)
titulo.Text = "🎵 Rádio"
titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
titulo.BackgroundTransparency = 1
titulo.Font = Enum.Font.GothamBold
titulo.TextScaled = true
titulo.Parent = frame

-- Lista de músicas
local musicas = {
    ["Lo-fi"] = "rbxassetid://1843521924",
    ["Eletrônica"] = "rbxassetid://1846780217",
    ["Rap"] = "rbxassetid://2255192665",
    ["Rock"] = "rbxassetid://1836780466",
    ["Funk"] = "rbxassetid://1844960573"
}

-- Cria o som
local sound = Instance.new("Sound")
sound.Parent = workspace
sound.Volume = 5

-- Função para criar botões estilizados
local yPos = 60
local buttons = {}
for nome, id in pairs(musicas) do
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(0.9, 0, 0, 40)
    button.Position = UDim2.new(0.05, 0, 0, yPos)
    button.Text = nome
    button.TextScaled = true
    button.BackgroundColor3 = Color3.fromRGB(55, 55, 60)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Parent = frame

    -- Hover Effect
    button.MouseEnter:Connect(function()
        button.BackgroundColor3 = Color3.fromRGB(70, 70, 80)
    end)
    button.MouseLeave:Connect(function()
        button.BackgroundColor3 = Color3.fromRGB(55, 55, 60)
    end)

    -- Toca música
    button.MouseButton1Click:Connect(function()
        if sound.IsPlaying then
            sound:Stop()
        end
        sound.SoundId = id
        sound:Play()
    end)

    yPos = yPos + 50
    table.insert(buttons, button)
end

-- Botão de parar música
local stopButton = Instance.new("TextButton")
stopButton.Size = UDim2.new(0.9, 0, 0, 40)
stopButton.Position = UDim2.new(0.05, 0, 0, yPos)
stopButton.Text = "⏹ Parar Música"
stopButton.TextScaled = true
stopButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
stopButton.TextColor3 = Color3.fromRGB(255, 255, 255)
stopButton.Parent = frame

stopButton.MouseEnter:Connect(function()
    stopButton.BackgroundColor3 = Color3.fromRGB(230, 70, 70)
end)
stopButton.MouseLeave:Connect(function()
    stopButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
end)

stopButton.MouseButton1Click:Connect(function()
    if sound.IsPlaying then
        sound:Stop()
    end
end)

-- Função de animação para abrir/fechar
local TweenService = game:GetService("TweenService")
local openSize = UDim2.new(0, 300, 0, yPos + 50)
local closedSize = UDim2.new(0, 0, 0, 0)

local menuAberto = false

local function toggleMenu()
    local tweenInfo = TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local goal = {Size = menuAberto and closedSize or openSize}
    local tween = TweenService:Create(frame, tweenInfo, goal)
    tween:Play()
    menuAberto = not menuAberto
end

-- Abrir/fechar com a tecla R
local UserInputService = game:GetService("UserInputService")
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.R then
        toggleMenu()
    end
end)
