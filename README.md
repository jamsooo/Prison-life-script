-- R3lichaxx Futuristic Hub (Part 1)
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local Plr = Players.LocalPlayer
repeat task.wait() until Plr:FindFirstChild("PlayerGui")

------------------------------------------------------------
-- 🟦 LOADING SCREEN
------------------------------------------------------------
local loadGui = Instance.new("ScreenGui", Plr.PlayerGui)
loadGui.Name = "R3lichaxxLoading"
loadGui.IgnoreGuiInset = true

local bg = Instance.new("Frame", loadGui)
bg.Size = UDim2.new(1,0,1,0)
bg.BackgroundColor3 = Color3.fromRGB(5, 5, 15)

-- Moving lines (code scan effect)
for i = 1, 25 do
	local line = Instance.new("Frame", bg)
	line.Size = UDim2.new(math.random(1,5)/100,0,0,2)
	line.Position = UDim2.new(math.random(),0,math.random(),0)
	line.BackgroundColor3 = Color3.fromRGB(0, 170 + math.random(0,85), 255)
	line.BackgroundTransparency = 0.3
	TweenService:Create(line, TweenInfo.new(3 + math.random()), {Position = UDim2.new(math.random(),0,1.2,0)}):Play()
	task.delay(math.random(), function()
		line:Destroy()
	end)
end

local title = Instance.new("TextLabel", bg)
title.Text = "Made by R3lichaxx"
title.Font = Enum.Font.Arcade
title.TextScaled = true
title.Size = UDim2.new(1,0,0.15,0)
title.Position = UDim2.new(0,0,0.35,0)
title.TextColor3 = Color3.fromRGB(180, 0, 255)
title.BackgroundTransparency = 1

local barBack = Instance.new("Frame", bg)
barBack.Size = UDim2.new(0.6,0,0.025,0)
barBack.Position = UDim2.new(0.2,0,0.55,0)
barBack.BackgroundColor3 = Color3.fromRGB(20,20,40)
barBack.BorderSizePixel = 0
barBack.BackgroundTransparency = 0.3

local bar = Instance.new("Frame", barBack)
bar.Size = UDim2.new(0,0,1,0)
bar.BackgroundColor3 = Color3.fromRGB(110,0,255)
bar.BorderSizePixel = 0

TweenService:Create(bar, TweenInfo.new(3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(1,0,1,0)}):Play()
task.wait(3)
TweenService:Create(title, TweenInfo.new(1), {TextTransparency = 1}):Play()
TweenService:Create(bg, TweenInfo.new(1), {BackgroundTransparency = 1}):Play()
task.wait(1)
loadGui:Destroy()

------------------------------------------------------------
-- 🟪 HUB BASE UI
------------------------------------------------------------
local gui = Instance.new("ScreenGui", Plr.PlayerGui)
gui.Name = "R3lichaxxHub"
gui.ResetOnSpawn = false

local hub = Instance.new("Frame", gui)
hub.Size = UDim2.new(0, 580, 0, 420)
hub.AnchorPoint = Vector2.new(0.5,0.5)
hub.Position = UDim2.new(0.5,0,0.5,0)
hub.BackgroundColor3 = Color3.fromRGB(15, 0, 35)
hub.BackgroundTransparency = 0.25
hub.Active, hub.Draggable = true, true

local gradient = Instance.new("UIGradient", hub)
gradient.Color = ColorSequence.new{
	ColorSequenceKeypoint.new(0, Color3.fromRGB(120, 0, 255)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 200, 255))
}
gradient.Rotation = 45

local corner = Instance.new("UICorner", hub)
corner.CornerRadius = UDim.new(0,10)

local glow = Instance.new("UIStroke", hub)
glow.Thickness = 2.2
glow.Color = Color3.fromRGB(120,0,255)
glow.Transparency = 0.25

-- Animated glow pulse
task.spawn(function()
	while task.wait(1.5) do
		TweenService:Create(glow, TweenInfo.new(1), {Transparency = 0.05}):Play()
		task.wait(1)
		TweenService:Create(glow, TweenInfo.new(1), {Transparency = 0.3}):Play()
	end
end)

-- Title
local title2 = Instance.new("TextLabel", hub)
title2.Text = "R3lichaxx HUB"
title2.Font = Enum.Font.Code
title2.TextScaled = true
title2.Size = UDim2.new(1,0,0.15,0)
title2.TextColor3 = Color3.fromRGB(170, 0, 255)
title2.BackgroundTransparency = 1

-- Placeholder for next script
local subtitle = Instance.new("TextLabel", hub)
subtitle.Text = "Initializing systems..."
subtitle.Font = Enum.Font.Code
subtitle.TextScaled = true
subtitle.Size = UDim2.new(1,0,0.1,0)
subtitle.Position = UDim2.new(0,0,0.15,0)
subtitle.TextColor3 = Color3.fromRGB(0,180,255)
subtitle.BackgroundTransparency = 1

task.wait(0.7)
subtitle.Text = "Systems ready."

-- Ready for Part 2 (Feature Panel)
print("[R3lichaxx] Part 1 loaded successfully. Ready for Part 2.")

-- R3lichaxx Futuristic Hub (Part 2)
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")

local Plr = Players.LocalPlayer
repeat task.wait() until Plr:FindFirstChild("PlayerGui"):FindFirstChild("R3lichaxxHub")

local gui = Plr.PlayerGui.R3lichaxxHub
local hub = gui:FindFirstChildWhichIsA("Frame")

------------------------------------------------------------
-- Utility: pop-up notifications (local only)
------------------------------------------------------------
local function popup(text, color)
	local note = Instance.new("TextLabel", gui)
	note.Size = UDim2.new(0,260,0,40)
	note.AnchorPoint = Vector2.new(.5,0)
	note.Position = UDim2.new(.5,0,0.08,0)
	note.BackgroundColor3 = color or Color3.fromRGB(20,20,50)
	note.BackgroundTransparency = 0.15
	note.Text = text
	note.Font = Enum.Font.Code
	note.TextScaled = true
	note.TextColor3 = Color3.fromRGB(0,255,255)
	local corner = Instance.new("UICorner",note)
	TweenService:Create(note, TweenInfo.new(.3), {Position=UDim2.new(.5,0,0.05,0)}):Play()
	task.wait(2.3)
	TweenService:Create(note, TweenInfo.new(.4), {TextTransparency=1,BackgroundTransparency=1}):Play()
	task.wait(.4)
	note:Destroy()
end

------------------------------------------------------------
-- Tabs container
------------------------------------------------------------
local tabBar = Instance.new("Frame", hub)
tabBar.Size = UDim2.new(1,0,0,40)
tabBar.Position = UDim2.new(0,0,0.15,0)
tabBar.BackgroundTransparency = 1

local pagesFrame = Instance.new("Frame", hub)
pagesFrame.Size = UDim2.new(1,0,0.75,0)
pagesFrame.Position = UDim2.new(0,0,0.25,0)
pagesFrame.BackgroundTransparency = 1

local activePage = nil
local function newPage(name)
	local frame = Instance.new("Frame", pagesFrame)
	frame.Size = UDim2.new(1,0,1,0)
	frame.Visible = false
	frame.BackgroundTransparency = 1
	return frame
end

------------------------------------------------------------
-- Tab button helper
------------------------------------------------------------
local function createTabButton(txt,order,page)
	local btn = Instance.new("TextButton", tabBar)
	btn.Size = UDim2.new(0,120,1,0)
	btn.Position = UDim2.new(0,(order-1)*125,0,0)
	btn.Text = txt
	btn.Font = Enum.Font.Code
	btn.TextColor3 = Color3.fromRGB(180,0,255)
	btn.TextScaled = true
	btn.BackgroundColor3 = Color3.fromRGB(25,0,50)
	local c = Instance.new("UICorner",btn)
	btn.MouseEnter:Connect(function()
		TweenService:Create(btn,TweenInfo.new(.15),{BackgroundColor3=Color3.fromRGB(50,0,100)}):Play()
	end)
	btn.MouseLeave:Connect(function()
		TweenService:Create(btn,TweenInfo.new(.15),{BackgroundColor3=Color3.fromRGB(25,0,50)}):Play()
	end)
	btn.MouseButton1Click:Connect(function()
		for _,f in ipairs(pagesFrame:GetChildren()) do f.Visible=false end
		page.Visible=true
		popup("Opened "..txt.." tab")
	end)
end

------------------------------------------------------------
-- 🧭 Pages
------------------------------------------------------------
local playerPage = newPage("Player")
local effectsPage = newPage("Effects")
local settingsPage = newPage("Settings")

createTabButton("Player",1,playerPage)
createTabButton("Effects",2,effectsPage)
createTabButton("Settings",3,settingsPage)

------------------------------------------------------------
-- 🟢 Player Page
------------------------------------------------------------
local function mkButton(parent,text,pos,callback)
	local b = Instance.new("TextButton", parent)
	b.Size = UDim2.new(0,180,0,40)
	b.Position = pos
	b.BackgroundColor3 = Color3.fromRGB(30,0,70)
	b.TextColor3 = Color3.fromRGB(0,255,255)
	b.Font = Enum.Font.Code
	b.TextScaled = true
	Instance.new("UICorner", b)
	b.MouseButton1Click:Connect(callback)
	b.MouseEnter:Connect(function() TweenService:Create(b,TweenInfo.new(.1),{BackgroundColor3=Color3.fromRGB(70,0,140)}):Play() end)
	b.MouseLeave:Connect(function() TweenService:Create(b,TweenInfo.new(.1),{BackgroundColor3=Color3.fromRGB(30,0,70)}):Play() end)
	return b
end

-- Change walkspeed (local)
mkButton(playerPage,"Set WalkSpeed",UDim2.new(0,40,0,40),function()
	local hum = Plr.Character and Plr.Character:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.WalkSpeed = 24
		popup("WalkSpeed set to 24",Color3.fromRGB(0,60,120))
	end
end)

-- Toggle fly (visual local hover)
local flying=false
mkButton(playerPage,"Toggle Fly",UDim2.new(0,40,0,100),function()
	local char = Plr.Character
	if not char then return end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end
	flying=not flying
	popup(flying and "Fly Enabled" or "Fly Disabled")
	RunService:UnbindFromRenderStep("R3Fly")
	if flying then
		RunService:BindToRenderStep("R3Fly",Enum.RenderPriority.Input.Value,function()
			if UIS:IsKeyDown(Enum.KeyCode.Space) then
				root.Velocity = Vector3.new(0,40,0)
			elseif UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
				root.Velocity = Vector3.new(0,-40,0)
			else
				root.Velocity = Vector3.new(0,0,0)
			end
		end)
	end
end)

------------------------------------------------------------
-- 🌀 Effects Page
------------------------------------------------------------
mkButton(effectsPage,"Pulse Glow",UDim2.new(0,40,0,40),function()
	popup("Pulsing glow...")
	for i=1,3 do
		hub.BackgroundTransparency = 0.15
		task.wait(.15)
		hub.BackgroundTransparency = 0.3
		task.wait(.15)
	end
end)

mkButton(effectsPage,"Random Color",UDim2.new(0,40,0,100),function()
	local r=Color3.fromRGB(math.random(0,255),math.random(0,255),math.random(0,255))
	TweenService:Create(hub:FindFirstChildOfClass("UIGradient"),TweenInfo.new(.4),{Color=ColorSequence.new(r,Color3.fromRGB(0,200,255))}):Play()
	popup("Gradient shifted!")
end)

------------------------------------------------------------
-- ⚙️ Settings Page
------------------------------------------------------------
mkButton(settingsPage,"Reset UI",UDim2.new(0,40,0,40),function()
	for _,obj in ipairs(gui:GetChildren()) do
		if obj:IsA("TextLabel") and obj.Text:find("popup") then obj:Destroy() end
	end
	popup("UI Reset",Color3.fromRGB(255,0,120))
end)

mkButton(settingsPage,"Close Hub",UDim2.new(0,40,0,100),function()
	gui.Enabled = false
	popup("Hub hidden - re-enable in Explorer",Color3.fromRGB(120,0,255))
end)

------------------------------------------------------------
-- Start
------------------------------------------------------------
playerPage.Visible=true
popup("R3lichaxx Hub Ready",Color3.fromRGB(0,180,255))
