local Players = game:GetService("Players")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local flying = false
local bodyVelocity

local function Fly()
	if flying then return end
	flying = true

	bodyVelocity = Instance.new("BodyVelocity")
	bodyVelocity.MaxForce = Vector3.new(1e9, 1e9, 1e9)
	bodyVelocity.Parent = humanoidRootPart

	RunService.RenderStepped:Connect(function()
		if flying and bodyVelocity then
			local dir = humanoidRootPart.CFrame.LookVector
			bodyVelocity.Velocity = dir * 60
		end
	end)
end

local function StopFly()
	flying = false
	if bodyVelocity then
		bodyVelocity:Destroy()
		bodyVelocity = nil
	end
end

script.Parent.MouseButton1Click:Connect(function()
	if flying then
		StopFly()
	else
		Fly()
	end
end)
