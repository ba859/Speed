local Players = game:GetService("Players")
local player = Players.LocalPlayer

local SPEED_MULTIPLIER = 1.5

local function applySpeed(char)
	local hum = char:WaitForChild("Humanoid")

	-- tốc độ gốc Roblox
	local baseSpeed = 16
	hum.WalkSpeed = baseSpeed * SPEED_MULTIPLIER

	-- phòng game reset WalkSpeed
	hum:GetPropertyChangedSignal("WalkSpeed"):Connect(function()
		if hum.WalkSpeed < baseSpeed * SPEED_MULTIPLIER then
			hum.WalkSpeed = baseSpeed * SPEED_MULTIPLIER
		end
	end)
end

if player.Character then
	applySpeed(player.Character)
end

player.CharacterAdded:Connect(applySpeed)
