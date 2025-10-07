--// شريط تحذيري مشابه للصورة + تحسين أداء بسيط + AFK آمن + نص يغطي الشريط بخط أكبر شوي
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer

-- ====== إعداد سريع لتعديل حجم الخط بسهولة ======
local TEXT_SIZE = 35 -- خط أكبر شوي بدون مبالغة

-- ====== GUI في PlayerGui ======
local gui = Instance.new("ScreenGui")
gui.Name = "PerformanceHelper"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")
gui.IgnoreGuiInset = true

-- ====== الإطار الأسود (مصغر الجوانب 90% عرض) ======
local bg = Instance.new("Frame")
bg.Size = UDim2.new(0.90, 0, 0, 72)        -- عرض 90%، ارتفاع 72 بكسل
bg.Position = UDim2.new(0.05, 0, 0.15, 0)  -- موقع من فوق
bg.BackgroundColor3 = Color3.fromRGB(0,0,0)
bg.BorderSizePixel = 0
bg.Active = false
bg.Parent = gui

local uicorner = Instance.new("UICorner", bg)
uicorner.CornerRadius = UDim.new(0, 6)

-- ====== النص يغطي الشريط بشكل متوسط مع الخط الأكبر شوي ======
local warning = Instance.new("TextLabel")
warning.Size = UDim2.new(1, -10, 1, 0)  -- يغطي تقريبًا كامل الإطار
warning.Position = UDim2.new(0.01, 0, 0, 0)
warning.BackgroundTransparency = 1
warning.Text = "⚠️  ضغط مرتفع - تم تقليل الجودة"
warning.TextColor3 = Color3.fromRGB(255, 221, 51)
warning.TextScaled = false
warning.Font = Enum.Font.SourceSansBold
warning.TextSize = TEXT_SIZE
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

print("[PerformanceHelper] جاهز — الشريط الأسود والنص يغطيه بشكل متوسط، والخط أكبر شوي.")
