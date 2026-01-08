--// Advanced UI Library - Fase 1
--// Coloque este arquivo no GitHub
--// Uso via: loadstring(game:HttpGet("RAW_URL"))()

local Players = game:GetService("Players")
local Player = Players.LocalPlayer

local Library = {}
Library.__index = Library

-- ================= WINDOW =================
function Library:CreateWindow(title)
	local Window = {}
	Window.Tabs = {}

	local gui = Instance.new("ScreenGui")
	gui.Name = "AdvancedUILib"
	gui.ResetOnSpawn = false
	gui.Parent = Player:WaitForChild("PlayerGui")

	local main = Instance.new("Frame")
	main.Size = UDim2.new(0, 520, 0, 350)
	main.Position = UDim2.new(0.5, -260, 0.5, -175)
	main.BackgroundColor3 = Color3.fromRGB(30,30,30)
	main.Parent = gui
	main.Active = true
	main.Draggable = true
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

	local titleLabel = Instance.new("TextLabel")
	titleLabel.Size = UDim2.new(1, -20, 0, 40)
	titleLabel.Position = UDim2.new(0, 10, 0, 0)
	titleLabel.Text = title or "Window"
	titleLabel.TextColor3 = Color3.new(1,1,1)
	titleLabel.Font = Enum.Font.GothamBold
	titleLabel.TextSize = 18
	titleLabel.BackgroundTransparency = 1
	titleLabel.Parent = main

	local tabBar = Instance.new("Frame")
	tabBar.Size = UDim2.new(0, 140, 1, -50)
	tabBar.Position = UDim2.new(0, 0, 0, 50)
	tabBar.BackgroundColor3 = Color3.fromRGB(25,25,25)
	tabBar.Parent = main

	local pages = Instance.new("Frame")
	pages.Size = UDim2.new(1, -150, 1, -60)
	pages.Position = UDim2.new(0, 150, 0, 50)
	pages.BackgroundTransparency = 1
	pages.Parent = main

	-- ================= TAB =================
	function Window:CreateTab(name)
		local Tab = {}

		local tabButton = Instance.new("TextButton")
		tabButton.Size = UDim2.new(1, -10, 0, 40)
		tabButton.Position = UDim2.new(0, 5, 0, (#tabBar:GetChildren()-1) * 45)
		tabButton.Text = name
		tabButton.Font = Enum.Font.Gotham
		tabButton.TextSize = 14
		tabButton.TextColor3 = Color3.new(1,1,1)
		tabButton.BackgroundColor3 = Color3.fromRGB(40,40,40)
		tabButton.Parent = tabBar
		Instance.new("UICorner", tabButton).CornerRadius = UDim.new(0, 6)

		local page = Instance.new("ScrollingFrame")
		page.Size = UDim2.new(1, 0, 1, 0)
		page.CanvasSize = UDim2.new(0,0,0,0)
		page.ScrollBarImageTransparency = 1
		page.Visible = false
		page.Parent = pages

		local layout = Instance.new("UIListLayout", page)
		layout.Padding = UDim.new(0, 10)

		tabButton.MouseButton1Click:Connect(function()
			for _, p in ipairs(pages:GetChildren()) do
				if p:IsA("ScrollingFrame") then
					p.Visible = false
				end
			end
			page.Visible = true
		end)

		-- ================= SECTION =================
		function Tab:CreateSection(title)
			local Section = {}

			local sectionFrame = Instance.new("Frame")
			sectionFrame.Size = UDim2.new(1, -10, 0, 40)
			sectionFrame.BackgroundColor3 = Color3.fromRGB(35,35,35)
			sectionFrame.Parent = page
			Instance.new("UICorner", sectionFrame).CornerRadius = UDim.new(0, 8)

			local sectionTitle = Instance.new("TextLabel")
			sectionTitle.Size = UDim2.new(1, -10, 0, 30)
			sectionTitle.Position = UDim2.new(0, 5, 0, 5)
			sectionTitle.Text = title
			sectionTitle.Font = Enum.Font.GothamBold
			sectionTitle.TextSize = 14
			sectionTitle.TextColor3 = Color3.new(1,1,1)
			sectionTitle.BackgroundTransparency = 1
			sectionTitle.Parent = sectionFrame

			local content = Instance.new("UIListLayout", sectionFrame)
			content.Padding = UDim.new(0, 8)

			content:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
				sectionFrame.Size = UDim2.new(1, -10, 0, content.AbsoluteContentSize.Y + 10)
				page.CanvasSize = UDim2.new(0,0,0, layout.AbsoluteContentSize.Y + 10)
			end)

			-- ================= BUTTON =================
			function Section:AddButton(text, callback)
				local btn = Instance.new("TextButton")
				btn.Size = UDim2.new(1, -20, 0, 35)
				btn.Text = text
				btn.Font = Enum.Font.Gotham
				btn.TextSize = 14
				btn.TextColor3 = Color3.new(1,1,1)
				btn.BackgroundColor3 = Color3.fromRGB(60,60,60)
				btn.Parent = sectionFrame
				Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

				btn.MouseButton1Click:Connect(function()
					if callback then callback() end
				end)
			end

			-- ================= TOGGLE =================
			function Section:AddToggle(text, default, callback)
				local toggled = default or false

				local toggle = Instance.new("TextButton")
				toggle.Size = UDim2.new(1, -20, 0, 35)
				toggle.Font = Enum.Font.Gotham
				toggle.TextSize = 14
				toggle.TextColor3 = Color3.new(1,1,1)
				toggle.Parent = sectionFrame
				Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 6)

				local function refresh()
					if toggled then
						toggle.Text = text .. " : ON"
						toggle.BackgroundColor3 = Color3.fromRGB(40,120,40)
					else
						toggle.Text = text .. " : OFF"
						toggle.BackgroundColor3 = Color3.fromRGB(80,40,40)
					end
					if callback then callback(toggled) end
				end

				refresh()

				toggle.MouseButton1Click:Connect(function()
					toggled = not toggled
					refresh()
				end)
			end

			return Section
		end

		table.insert(Window.Tabs, Tab)
		if #Window.Tabs == 1 then
			page.Visible = true
		end

		return Tab
	end

	return Window
end

return Library
