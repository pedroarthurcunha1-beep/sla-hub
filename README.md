# sla-hub-- LocalScript

-- Serviços
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local humanoid = char:WaitForChild("Humanoid")

-- Criando a GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame principal
local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 200, 0, 150)
Frame.Position = UDim2.new(0.05, 0, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Frame.BackgroundTransparency = 0.2
Frame.Parent = ScreenGui

-- Criando botão WalkSpeed
local WalkButton = Instance.new("TextButton")
WalkButton.Size = UDim2.new(1, -20, 0, 40)
WalkButton.Position = UDim2.new(0, 10, 0, 10)
WalkButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
WalkButton.TextColor3 = Color3.fromRGB(255, 255, 255)
WalkButton.Text = "WalkSpeed: 16"
WalkButton.Parent = Frame

-- Criando botão JumpBoost
local JumpButton = Instance.new("TextButton")
JumpButton.Size = UDim2.new(1, -20, 0, 40)
JumpButton.Position = UDim2.new(0, 10, 0, 60)
JumpButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
JumpButton.TextColor3 = Color3.fromRGB(255, 255, 255)
JumpButton.Text = "JumpPower: 50"
JumpButton.Parent = Frame

-- Valores que podem ser alternados
local walkSpeeds = {16, 32, 50}
local currentWalk = 1

local jumpPowers = {50, 100, 150}
local currentJump = 1

-- Função do WalkSpeed
WalkButton.MouseButton1Click:Connect(function()
	currentWalk = currentWalk + 1
	if currentWalk > #walkSpeeds then
		currentWalk = 1
	end
	humanoid.WalkSpeed = walkSpeeds[currentWalk]
	WalkButton.Text = "WalkSpeed: " .. humanoid.WalkSpeed
end)

-- Função do JumpBoost
JumpButton.MouseButton1Click:Connect(function()
	currentJump = currentJump + 1
	if currentJump > #jumpPowers then
		currentJump = 1
	end
	humanoid.JumpPower = jumpPowers[currentJump]
	JumpButton.Text = "JumpPower: " .. humanoid.JumpPower
end)
