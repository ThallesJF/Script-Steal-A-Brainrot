-- Serviços
local player = game.Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local savedPosition = nil

-- GUI principal
local gui = Instance.new("ScreenGui")
gui.Name = "ThallesGUI"
gui.ResetOnSpawn = false
pcall(function() gui.Parent = game.CoreGui end)

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 300, 0, 220)
frame.Position = UDim2.new(0.5, -150, 0.5, -110)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 0
frame.Visible = false
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)

-- Título
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundTransparency = 1
title.Text = "🌟 Script do Thalles"
title.Font = Enum.Font.GothamBold
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 20

-- Status
local status = Instance.new("TextLabel", frame)
status.Size = UDim2.new(1, -20, 0, 30)
status.Position = UDim2.new(0, 10, 0, 35)
status.BackgroundTransparency = 1
status.Text = "🔁 Aguardando ação..."
status.Font = Enum.Font.Gotham
status.TextColor3 = Color3.fromRGB(180, 180, 180)
status.TextSize = 16
status.TextXAlignment = Enum.TextXAlignment.Left

-- Criar botão estilizado
local function createBtn(name, emoji, posY)
	local btn = Instance.new("TextButton", frame)
	btn.Size = UDim2.new(1, -20, 0, 40)
	btn.Position = UDim2.new(0, 10, 0, posY)
	btn.Text = emoji .. " " .. name
	btn.Font = Enum.Font.GothamBold
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.TextSize = 16
	btn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
	btn.BorderSizePixel = 0
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
	return btn
end

local saveBtn = createBtn("Salvar Posição", "💾", 75)
local tpBtn = createBtn("Voar até posição", "🛸", 125)
local minimizeBtn = createBtn("Minimizar", "🔽", 175)

-- Minimizar GUI
minimizeBtn.MouseButton1Click:Connect(function()
	frame.Visible = false
end)

-- Salvar posição
saveBtn.MouseButton1Click:Connect(function()
	local char = player.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if root then
		savedPosition = root.Position
		status.Text = "📍 Posição salva!"
	else
		status.Text = "❌ Personagem não encontrado!"
	end
end)

-- Voo automático com velocidade 50 e altura +5 studs
tpBtn.MouseButton1Click:Connect(function()
	local char = player.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	local humanoid = char and char:FindFirstChildOfClass("Humanoid")

	if root and humanoid and savedPosition then
		local flying = true
		local speed = 50
		local target = savedPosition + Vector3.new(0, 5, 0) -- ← ALTURA AJUSTADA PARA 5 STUDS
		status.Text = "🛸 Voando até o destino..."

		-- NoClip + Proteção
		for _, part in ipairs(char:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
		humanoid.PlatformStand = true

		local conn
		conn = RunService.Heartbeat:Connect(function()
			if not flying or not root or not root.Parent then
				conn:Disconnect()
				return
			end

			local pos = root.Position
			local distance = (target - pos).Magnitude

			if distance < 5 then
				flying = false
				conn:Disconnect()
				status.Text = "✅ Chegou com segurança!"

				task.delay(1.5, function()
					for _, part in ipairs(char:GetDescendants()) do
						if part:IsA("BasePart") then
							part.CanCollide = true
						end
					end
					humanoid.PlatformStand = false
					humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
				end)
			else
				local direction = (target - pos).Unit
				root.Velocity = direction * speed
			end
		end)
	else
		status.Text = "⚠️ Nenhuma posição salva ainda."
	end
end)

-- Drag da GUI principal
local dragging, dragInput, dragStart, startPos
frame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = frame.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

frame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UIS.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- Botão flutuante
local floatingBtn = Instance.new("TextButton", gui)
floatingBtn.Size = UDim2.new(0, 50, 0, 50)
floatingBtn.Position = UDim2.new(0, 20, 0.5, -25)
floatingBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
floatingBtn.Text = "📂"
floatingBtn.TextSize = 24
floatingBtn.Font = Enum.Font.GothamBold
floatingBtn.TextColor3 = Color3.new(1, 1, 1)
floatingBtn.BorderSizePixel = 0
floatingBtn.AutoButtonColor = true
floatingBtn.BackgroundTransparency = 0.1
Instance.new("UICorner", floatingBtn).CornerRadius = UDim.new(1, 0)

floatingBtn.MouseButton1Click:Connect(function()
	frame.Visible = not frame.Visible
end)

-- Drag do botão flutuante
local draggingFloat = false
local dragStartFloat, startPosFloat

floatingBtn.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingFloat = true
		dragStartFloat = input.Position
		startPosFloat = floatingBtn.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				draggingFloat = false
			end
		end)
	end
end)

UIS.InputChanged:Connect(function(input)
	if draggingFloat then
		local delta = input.Position - dragStartFloat
		floatingBtn.Position = UDim2.new(startPosFloat.X.Scale, startPosFloat.X.Offset + delta.X, startPosFloat.Y.Scale, startPosFloat.Y.Offset + delta.Y)
	end
end)

-- Finaliza
gui.Parent = game:GetService("CoreGui")
