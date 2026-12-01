--[[
  MM2 Hub (Lua, Roblox client executor)
  Features: role ESP, shoot murderer, gold bomb jump, normal bomb jump,
            speed glitch (jump speed), FOV changer, unload.
  NOT run in-game by the author. See CONFIG notes for what is unverified.
]]

if getgenv and getgenv().__MM2HUB_UNLOAD then
	pcall(getgenv().__MM2HUB_UNLOAD)
end

---------------------------------------------------------------------
-- CONFIG  (every build-dependent value lives here)
---------------------------------------------------------------------
local CONFIG = {
	-- Role detection by Tool name. Source: common MM2 behaviour, UNVERIFIED on the current build.
	-- Confirm: in the Explorer, check Players.<name>.Backpack / Character while holding each weapon.
	KnifeToolName = "Knife",
	GunToolName   = "Gun",

	-- Bomb tools (nil = feature gated). Must match the exact Tool.Name in the Backpack.
	-- Source: names you gave me ("Prank Bomb", "Gold Prank Bomb"); not checked against a live Backpack.
	-- A list is accepted too, e.g. { "Prank Bomb", "Other Name" }.
	NormalBombToolName = "Prank Bomb",
	GoldBombToolName   = "Gold Prank Bomb",
	-- Seconds to wait after equipping before the throw click, and after the throw before returning.
	BombEquipDelay = 0.15,

	-- Shoot: uncalibrated values.
	ShootLeadSeconds   = 0.10, -- target velocity lead, 0 disables
	ShootEquipDelay    = 0.15,
	ScreenInsetCompensation = true, -- adds GuiService inset to the click position; flip if clicks land too high

	-- Speed glitch (as described by you): while you are in the air after a jump, WalkSpeed is set to
	-- the chosen value; once you land, your normal WalkSpeed is restored.
	-- Default/limits are uncalibrated.
	SpeedValue = 32,
	SpeedMin = 16,
	SpeedMax = 200,
	SpeedStep = 4,

	-- FOV
	FovDefault = 70,
	FovMin = 30,
	FovMax = 120,
	FovStep = 5,

	EspUpdateInterval = 0.25,
}

local COLORS = {
	Murderer = Color3.fromRGB(255, 60, 60),
	Sheriff  = Color3.fromRGB(60, 140, 255),
	Innocent = Color3.fromRGB(70, 220, 110),
}

---------------------------------------------------------------------
-- Services / state
---------------------------------------------------------------------
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local GuiService = game:GetService("GuiService")
local VIM = game:GetService("VirtualInputManager")

local LocalPlayer = Players.LocalPlayer
local connections = {}
local espEntries = {} -- [Player] = {Highlight, Billboard, Label}
local state = {
	esp = false,
	speed = false,
	speedValue = CONFIG.SpeedValue,
	fov = false,
	fovValue = CONFIG.FovDefault,
	busy = false,
	alive = true,
}
local savedWalkSpeed = nil
local savedFov = nil

local function connect(signal, fn)
	local c = signal:Connect(fn)
	connections[#connections + 1] = c
	return c
end

---------------------------------------------------------------------
-- UI parent
---------------------------------------------------------------------
local function getUiParent()
	if gethui then
		local ok, h = pcall(gethui)
		if ok and h then return h end
	end
	local ok, core = pcall(function() return game:GetService("CoreGui") end)
	if ok and core then return core end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local gui = Instance.new("ScreenGui")
gui.Name = "MM2Hub"
gui.ResetOnSpawn = false
gui.Parent = getUiParent()

local espFolder = Instance.new("Folder")
espFolder.Name = "Esp"
espFolder.Parent = gui

---------------------------------------------------------------------
-- Status line
---------------------------------------------------------------------
local statusLabel
local function setStatus(text)
	if statusLabel then statusLabel.Text = tostring(text) end
end

---------------------------------------------------------------------
-- Pure helpers
---------------------------------------------------------------------
-- toolName: a string or a list of acceptable exact names.
local function findTool(player, toolName)
	if not toolName then return nil end
	local names = type(toolName) == "table" and toolName or { toolName }
	local backpack = player:FindFirstChildOfClass("Backpack")
	local char = player.Character
	for _, name in ipairs(names) do
		if backpack then
			local t = backpack:FindFirstChild(name)
			if t and t:IsA("Tool") then return t end
		end
		if char then
			local t = char:FindFirstChild(name)
			if t and t:IsA("Tool") then return t end
		end
	end
	return nil
end

local function getRole(player)
	if findTool(player, CONFIG.KnifeToolName) then return "Murderer" end
	if findTool(player, CONFIG.GunToolName) then return "Sheriff" end
	return "Innocent"
end

local function getHumanoid(player)
	local char = player.Character
	return char and char:FindFirstChildOfClass("Humanoid")
end

local function isAlive(player)
	local hum = getHumanoid(player)
	return hum ~= nil and hum.Health > 0
end

local function getRoot(player)
	local char = player.Character
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function finite3(v)
	return v.X == v.X and v.Y == v.Y and v.Z == v.Z
		and math.abs(v.X) < 1e7 and math.abs(v.Y) < 1e7 and math.abs(v.Z) < 1e7
end

---------------------------------------------------------------------
-- ESP
---------------------------------------------------------------------
local function removeEsp(player)
	local e = espEntries[player]
	if not e then return end
	for _, inst in ipairs({ e.Highlight, e.Billboard }) do
		if inst then pcall(function() inst:Destroy() end) end
	end
	espEntries[player] = nil
end

local function ensureEsp(player)
	local char = player.Character
	local root = getRoot(player)
	if not char or not root then
		removeEsp(player)
		return nil
	end
	local e = espEntries[player]
	if e and e.Adornee == char and e.Highlight.Parent then
		return e
	end
	removeEsp(player)

	local hl = Instance.new("Highlight")
	hl.Adornee = char
	hl.FillTransparency = 0.6
	hl.OutlineTransparency = 0
	hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	hl.Parent = espFolder

	local bb = Instance.new("BillboardGui")
	bb.Adornee = root
	bb.AlwaysOnTop = true
	bb.Size = UDim2.fromOffset(120, 20)
	bb.StudsOffset = Vector3.new(0, 3.2, 0)
	bb.Parent = espFolder

	local label = Instance.new("TextLabel")
	label.BackgroundTransparency = 1
	label.Size = UDim2.fromScale(1, 1)
	label.Font = Enum.Font.GothamBold
	label.TextSize = 13
	label.TextStrokeTransparency = 0.4
	label.Parent = bb

	e = { Highlight = hl, Billboard = bb, Label = label, Adornee = char }
	espEntries[player] = e
	return e
end

local function updateEsp()
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer then
			if isAlive(p) then
				local e = ensureEsp(p)
				if e then
					local role = getRole(p)
					local c = COLORS[role]
					e.Highlight.FillColor = c
					e.Highlight.OutlineColor = c
					e.Label.TextColor3 = c
					e.Label.Text = p.DisplayName .. " [" .. role .. "]"
				end
			else
				removeEsp(p)
			end
		end
	end
end

local function clearEsp()
	for p in pairs(espEntries) do removeEsp(p) end
end

connect(Players.PlayerRemoving, function(p) removeEsp(p) end)

task.spawn(function()
	while state.alive do
		if state.esp then
			local ok, err = pcall(updateEsp)
			if not ok then setStatus("ESP error: " .. tostring(err)) end
		end
		task.wait(CONFIG.EspUpdateInterval)
	end
end)

---------------------------------------------------------------------
-- Input helpers (aim by moving the cursor and clicking)
---------------------------------------------------------------------
local function worldToClick(worldPos)
	local cam = workspace.CurrentCamera
	if not cam or not finite3(worldPos) then return nil end
	local v, onScreen = cam:WorldToViewportPoint(worldPos)
	if not onScreen or v.Z <= 0 then return nil end
	local x, y = v.X, v.Y
	if CONFIG.ScreenInsetCompensation then
		local inset = GuiService:GetGuiInset()
		x, y = x + inset.X, y + inset.Y
	end
	return x, y
end

local function clickAt(x, y)
	pcall(function() VIM:SendMouseMoveEvent(x, y, game) end)
	task.wait(0.03)
	VIM:SendMouseButtonEvent(x, y, 0, true, game, 0)
	task.wait(0.03)
	VIM:SendMouseButtonEvent(x, y, 0, false, game, 0)
end

local function equip(tool)
	local hum = getHumanoid(LocalPlayer)
	if not hum or hum.Health <= 0 then return false end
	if tool.Parent ~= LocalPlayer.Character then
		hum:EquipTool(tool)
	end
	return true
end

---------------------------------------------------------------------
-- Shoot murderer
---------------------------------------------------------------------
local function findMurderer()
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isAlive(p) and findTool(p, CONFIG.KnifeToolName) then
			return p
		end
	end
	return nil
end

local function shootMurderer()
	if state.busy then return end
	state.busy = true
	local ok, err = pcall(function()
		if not isAlive(LocalPlayer) then setStatus("You are not alive."); return end
		local gun = findTool(LocalPlayer, CONFIG.GunToolName)
		if not gun then setStatus("You do not have the gun."); return end
		local murderer = findMurderer()
		if not murderer then setStatus("No murderer found."); return end
		local root = getRoot(murderer)
		if not root then setStatus("Murderer has no root part."); return end

		if not equip(gun) then setStatus("Could not equip gun."); return end
		task.wait(CONFIG.ShootEquipDelay)

		-- Recheck right before input: target may have died or changed.
		if not isAlive(murderer) or not findTool(murderer, CONFIG.KnifeToolName) then
			setStatus("Target changed, aborted.")
			return
		end
		local aim = root.Position + root.AssemblyLinearVelocity * CONFIG.ShootLeadSeconds
		local x, y = worldToClick(aim)
		if not x then setStatus("Murderer is off screen."); return end
		clickAt(x, y)
		setStatus("Shot at " .. murderer.DisplayName .. ".")
	end)
	if not ok then setStatus("Shoot error: " .. tostring(err)) end
	state.busy = false
end

---------------------------------------------------------------------
-- Bomb jump (gated until tool names are set)
-- Mechanic assumed: equip bomb, throw it at the ground under your feet so the blast launches you.
-- The real in-game bomb behaviour was not provided; verify and adjust.
---------------------------------------------------------------------
local function bombJump(toolName, label)
	if state.busy then return end
	if not toolName then
		setStatus(label .. " bomb tool name is not set in CONFIG.")
		return
	end
	state.busy = true
	local ok, err = pcall(function()
		if not isAlive(LocalPlayer) then setStatus("You are not alive."); return end
		local tool = findTool(LocalPlayer, toolName)
		if not tool then setStatus("You do not have the " .. label .. " bomb."); return end
		local root = getRoot(LocalPlayer)
		if not root then return end
		if not equip(tool) then setStatus("Could not equip bomb."); return end
		task.wait(CONFIG.BombEquipDelay)
		local x, y = worldToClick(root.Position - Vector3.new(0, 3, 0))
		if not x then setStatus("Feet point is off screen (look down)."); return end
		clickAt(x, y)
		setStatus(label .. " bomb thrown.")
	end)
	if not ok then setStatus("Bomb error: " .. tostring(err)) end
	state.busy = false
end

---------------------------------------------------------------------
-- Speed glitch: airborne -> WalkSpeed = state.speedValue; grounded -> original WalkSpeed restored.
-- savedWalkSpeed is only captured while grounded, so it never records our own override.
---------------------------------------------------------------------
local function isAirborne(hum)
	return hum.FloorMaterial == Enum.Material.Air
end

local function restoreSpeed()
	local hum = getHumanoid(LocalPlayer)
	if hum and savedWalkSpeed then hum.WalkSpeed = savedWalkSpeed end
	savedWalkSpeed = nil
end

local function setSpeed(on)
	state.speed = on
	if not on then restoreSpeed() end
end

connect(RunService.Heartbeat, function()
	if not state.speed then return end
	local hum = getHumanoid(LocalPlayer)
	if not hum or hum.Health <= 0 then return end
	if isAirborne(hum) then
		if savedWalkSpeed then
			hum.WalkSpeed = state.speedValue
		end
		-- savedWalkSpeed is nil only if we started airborne (e.g. toggled mid-air); wait for landing
		-- so the real default is captured instead of an unknown value.
	else
		if savedWalkSpeed then
			hum.WalkSpeed = savedWalkSpeed -- just landed: restore normal speed
		end
		savedWalkSpeed = hum.WalkSpeed -- capture/refresh default while grounded
	end
end)

connect(LocalPlayer.CharacterAdded, function()
	savedWalkSpeed = nil -- new humanoid, re-capture its default
end)

---------------------------------------------------------------------
-- FOV
---------------------------------------------------------------------
local function setFovEnabled(on)
	state.fov = on
	local cam = workspace.CurrentCamera
	if on then
		if cam and not savedFov then savedFov = cam.FieldOfView end
	else
		if cam and savedFov then cam.FieldOfView = savedFov end
		savedFov = nil
	end
end

connect(RunService.RenderStepped, function()
	if state.fov then
		local cam = workspace.CurrentCamera
		if cam then
			if not savedFov then savedFov = cam.FieldOfView end
			cam.FieldOfView = state.fovValue
		end
	end
end)

---------------------------------------------------------------------
-- UI
---------------------------------------------------------------------
local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(230, 330)
frame.Position = UDim2.fromOffset(40, 120)
frame.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
frame.BorderSizePixel = 0
frame.Active = true
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 8)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 28)
title.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
title.BorderSizePixel = 0
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.TextColor3 = Color3.new(1, 1, 1)
title.Text = "MM2 Hub"
title.Parent = frame
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 8)

-- Dragging
do
	local dragging, dragStart, startPos
	connect(title.InputBegan, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			dragging, dragStart, startPos = true, input.Position, frame.Position
		end
	end)
	connect(UserInputService.InputChanged, function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch) then
			local d = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
				startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
	connect(UserInputService.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
end

local nextY = 36
local function makeButton(text, onClick)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(1, -16, 0, 28)
	b.Position = UDim2.fromOffset(8, nextY)
	b.BackgroundColor3 = Color3.fromRGB(52, 52, 68)
	b.BorderSizePixel = 0
	b.Font = Enum.Font.Gotham
	b.TextSize = 13
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Text = text
	b.AutoButtonColor = true
	b.Parent = frame
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	connect(b.MouseButton1Click, function() onClick(b) end)
	nextY = nextY + 34
	return b
end

local function makeToggle(name, onChange)
	local on = false
	makeButton(name .. ": OFF", function(b)
		on = not on
		b.Text = name .. (on and ": ON" or ": OFF")
		b.BackgroundColor3 = on and Color3.fromRGB(40, 120, 70) or Color3.fromRGB(52, 52, 68)
		onChange(on)
	end)
end

makeToggle("Role ESP", function(on)
	state.esp = on
	if not on then clearEsp() end
end)
makeButton("Shoot Murderer", function() task.spawn(shootMurderer) end)
makeButton("Gold Bomb Jump", function() task.spawn(bombJump, CONFIG.GoldBombToolName, "Gold") end)
makeButton("Normal Bomb Jump", function() task.spawn(bombJump, CONFIG.NormalBombToolName, "Normal") end)
-- Label with -/+ buttons that edits a clamped number in `state`.
local function makeStepper(prefix, key, min, max, step)
	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -96, 0, 28)
	label.Position = UDim2.fromOffset(48, nextY)
	label.BackgroundTransparency = 1
	label.Font = Enum.Font.Gotham
	label.TextSize = 13
	label.TextColor3 = Color3.new(1, 1, 1)
	label.Text = prefix .. " " .. state[key]
	label.Parent = frame

	local function adjust(delta)
		state[key] = math.clamp(state[key] + delta, min, max)
		label.Text = prefix .. " " .. state[key]
	end
	for _, def in ipairs({ { "-", 8, -step }, { "+", 190, step } }) do
		local b = Instance.new("TextButton")
		b.Size = UDim2.fromOffset(32, 28)
		b.Position = UDim2.fromOffset(def[2], nextY)
		b.BackgroundColor3 = Color3.fromRGB(52, 52, 68)
		b.BorderSizePixel = 0
		b.Font = Enum.Font.GothamBold
		b.TextSize = 16
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Text = def[1]
		b.Parent = frame
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
		connect(b.MouseButton1Click, function() adjust(def[3]) end)
	end
	nextY = nextY + 34
end

makeToggle("Speed Glitch", setSpeed)
makeStepper("Speed", "speedValue", CONFIG.SpeedMin, CONFIG.SpeedMax, CONFIG.SpeedStep)
makeToggle("FOV Changer", setFovEnabled)
makeStepper("FOV", "fovValue", CONFIG.FovMin, CONFIG.FovMax, CONFIG.FovStep)

statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, -16, 0, 34)
statusLabel.Position = UDim2.fromOffset(8, nextY)
statusLabel.BackgroundTransparency = 1
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 11
statusLabel.TextWrapped = true
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.TextYAlignment = Enum.TextYAlignment.Top
statusLabel.TextColor3 = Color3.fromRGB(180, 180, 190)
statusLabel.Text = "Ready."
statusLabel.Parent = frame
nextY = nextY + 38

---------------------------------------------------------------------
-- Unload (single cleanup path)
---------------------------------------------------------------------
local function unload()
	state.alive = false
	setSpeed(false)
	setFovEnabled(false)
	clearEsp()
	for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
	table.clear(connections)
	pcall(function() gui:Destroy() end)
	if getgenv then getgenv().__MM2HUB_UNLOAD = nil end
end

makeButton("Unload", function() unload() end)
frame.Size = UDim2.fromOffset(230, nextY + 8)

if getgenv then getgenv().__MM2HUB_UNLOAD = unload end
