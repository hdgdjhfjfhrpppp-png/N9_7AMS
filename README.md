--// شريط تحذيري 80% عرض + نص مختصر مع ⚠️
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer

-- ====== GUI في PlayerGui ======
local gui = Instance.new("ScreenGui")
gui.Name = "PerformanceHelper"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")
gui.IgnoreGuiInset = true

-- ====== الإطار الأسود (عرض 80%) ======
local bg = Instance.new("Frame")
bg.Size = UDim2.new(0.80, 0, 0, 72)
bg.Position = UDim2.new(0.10, 0, 0.15, 0)
bg.BackgroundColor3 = Color3.fromRGB(0,0,0)
bg.BorderSizePixel = 0
bg.Active = false
bg.Parent = gui

local uicorner = Instance.new("UICorner", bg)
uicorner.CornerRadius = UDim.new(0, 6)

-- ====== نص مختصر يغطي الشريط مع ⚠️ ======
local warning = Instance.new("TextLabel")
warning.Size = UDim2.new(1, 0, 1, 0)
warning.Position = UDim2.new(0, 0, 0, 0)
warning.BackgroundTransparency = 1
warning.Text = "⚠️  ضغط مرتفع - تم تقليل الجودة"
warning.TextColor3 = Color3.fromRGB(255, 221, 51)
warning.TextScaled = true
warning.Font = Enum.Font.SourceSansBold
warning.TextXAlignment = Enum.TextXAlignment.Center
warning.TextYAlignment = Enum.TextYAlignment.Center
warning.Parent = bg

-- ====== تعطيل الأصوات ======
for _, s in pairs(SoundService:GetDescendants()) do
    if s:IsA("Sound") then
        pcall(function() s.Volume = 0 end)
    end
end

-- ====== تنعيم المابات ======
local function softenMap()
    for _, part in pairs(Workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            pcall(function()
                part.Material = Enum.Material.SmoothPlastic
                part.CastShadow = false
                part.Reflectance = 0
            end)
        end
    end
end
softenMap()

-- ====== تحسينات عامة ======
pcall(function() Lighting.GlobalShadows = false end)
pcall(function() Lighting.FogEnd = 9e9 end)
pcall(function()
    Workspace.Terrain.WaterWaveSize = 0
    Workspace.Terrain.WaterWaveSpeed = 0
    Workspace.Terrain.WaterReflectance = 0
    Workspace.Terrain.WaterTransparency = 0
end)

-- ====== AFK آمن ======
local VirtualUser = game:GetService("VirtualUser")
player.Idled:Connect(function()
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new(0,0))
    end)
end)

print("[PerformanceHelper] جاهز — النص المختصر مع ⚠️ يغطي الشريط الأسود.")
