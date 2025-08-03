-- واجهة باسم 7MAS_N9
local OrionLib = loadstring(game:HttpGet(('https://raw.githubusercontent.com/jensonhirst/Orion/main/source')))()
local Window = OrionLib:MakeWindow({
    Name = "7MAS_N9",
    HidePremium = false,
    SaveConfig = true,
    ConfigFolder = "HassanScripts"
})

-- تبويب سكربتاتي الصملة 🔥
local Tab = Window:MakeTab({
    Name = "سكربتاتي الصملة 🔥",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

Tab:AddButton({
    Name = "تشغيل سكربت رحمه (VR7)",
    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/VR7ss/OMK/refs/heads/main/VR7-ON-TOP"))()
    end
})
Tab:AddButton({
    Name = "تشغيل سكربت صملات (HAMODAH)",
    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/SALAH142876/HAMODAH_ON_TOP/refs/heads/main/Protected_7545697692462583.txt"))()
    end
})
Tab:AddButton({
    Name = "تشغيل Auto Click (MADARA)",
    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/MADARA9223/AUTO-CLICK/refs/heads/main/MADARA%20AUTO%20CLICK"))()
    end
})
Tab:AddButton({
    Name = "تشغيل سكربت رحمه القمر 🌙",
    Callback = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/n0kc/AtomicHub/main/Map-Al-Biout.lua"))()
    end
})

-- تبويب الاوامر 🧩
local CommandsTab = Window:MakeTab({
    Name = "اوامر 🧩",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

local Commands = {
    "Autokeypress",
    "Autokeypress nan",
    "Autokeypress inf",
    "Autokeypress 400",
    "Autokeypress w",
    "Autokeypress h",
    "Autokeypress w 400",
    "Autokeypress h 400",
    "Autokeypress down 400",
    "Autokeypress space 400",
    "Autokeypress h downdealkey",
    "Autokeypress w downdealkey",
    "antiafk",
    "antikick",
    "antiidle",
    "2022materials",
    "nogshadown",
    "nogshadown 40",
    "nogui",
    "nofog",
    "nofog 0.1",
    "nofog nan",
    "nofog inf",
    "noted",
    "nolight",
    "brightness nan",
    "brightness inf",
    "backtrack 0.1",
    "backtrack nan",
    "backtrack inf",
    "backtrack 200",
    "despite folder",
    "datalimit 0",
    "datalimit nan",
    "datalimit inf",
    "reslicationlag nan",
    "reslicationlag inf",
    "reslicationlag 999",
    "Replicationlag 999",
    "Replicationlag nan",
    "Replicationlag inf",
    "freezeua",
    "fr",
    "fb",
    "DS",
    "backtrack 1000",
    "datalimit 660"
}

for _, cmd in pairs(Commands) do
    CommandsTab:AddButton({
        Name = cmd,
        Callback = function()
            game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(cmd, "All")
        end
    })
end

-- تبويب كل طرق وسكربتات حسن (كبيرهم)
local HassanTab = Window:MakeTab({
    Name = "كل طرق وسكربتات حسن (كبيرهم)",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

-- سكربت تقليل لاج
HassanTab:AddButton({
    Name = "تشغيل سكربت تقليل لاج | المطور حسن 👑",
    Callback = function()
        local Lighting = game:GetService("Lighting")

        Lighting.Brightness = 1
        Lighting.FogEnd = 1000000
        Lighting.GlobalShadows = false
        Lighting.Ambient = Color3.fromRGB(255, 255, 255)

        for _, v in pairs(Lighting:GetChildren()) do
            if v:IsA("BlurEffect") or v:IsA("SunRaysEffect") or v:IsA("BloomEffect") or v:IsA("DepthOfFieldEffect") then
                v:Destroy()
            end
        end

        for _, v in pairs(game.Players.LocalPlayer.Character:GetDescendants()) do
            if v:IsA("ParticleEmitter") or v:IsA("Trail") then
                v.Enabled = false
            end
        end

        game.Players.LocalPlayer.Character.DescendantAdded:Connect(function(v)
            if v:IsA("ParticleEmitter") or v:IsA("Trail") then
                v.Enabled = false
            end
        end)

        settings().Rendering.QualityLevel = Enum.QualityLevel.Level01

        print("✅ تم تفعيل سكربت تقليل اللاغ | صامل خفيف مايحمه جهازك 🔥")
    end
})

-- Infinity Patch v5.0
HassanTab:AddButton({
    Name = "تشغيل Infinity Patch v5.0 | المطور حسن 👑",
    Callback = function()
        local Players, RunService, TeleportService, Stats, VirtualUser =
            game:GetService("Players"),
            game:GetService("RunService"),
            game:GetService("TeleportService"),
            game:GetService("Stats"),
            game:GetService("VirtualUser")

        local player   = Players.LocalPlayer
        local placeId  = game.PlaceId
        local hopDelay = 7200
        local lagCap   = 150
        local memCap   = 2800

        player.Idled:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.zero)
        end)

        local function rejoin()
            for _ = 1,5 do
                pcall(function() TeleportService:Teleport(placeId, player) end)
                task.wait(5)
            end
        end
        player.OnTeleportFailed:Connect(rejoin)

        game.CoreGui.ChildAdded:Connect(function(obj)
            if obj:IsA("ScreenGui") and obj:FindFirstChildWhichIsA("TextLabel", true) then
                task.wait(2)
                rejoin()
            end
        end)

        task.spawn(function()
            while task.wait(30) do
                local ping   = Stats.Network.ServerStatsItem["Data Ping"]:GetValue()
                local memory = Stats:GetTotalMemoryUsageMb()

                if (tick() % hopDelay < 30) or ping > lagCap or memory > memCap then
                    TeleportService:Teleport(placeId)
                end
            end
        end)

        print("🔒 Infinity Patch v5.0 Loaded — stay safe, حسن 👑")
    end
})

-- تحسين الأداء المتقدم
HassanTab:AddButton({
    Name = "تشغيل سكربت تحسين الأداء المتقدم | المطور حسن 👑",
    Callback = function()
        settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
        game.Lighting.GlobalShadows = false
        game.Lighting.FogEnd = 100
        game.Lighting.Brightness = 1
        game.Lighting.TimeOfDay = "14:00:00"

        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Trail") then
                obj.Enabled = false
            end
        end

        print("✅ تم تفعيل سكربت تحسين الأداء المتقدم | صامل جداً 🔥")
    end
})

-- تحسين الفريمات وتقليل اللاق
HassanTab:AddButton({
    Name = "تشغيل سكربت تحسين الفريمات وتقليل اللاق | المطور حسن 👑",
    Callback = function()
        for _, v in pairs(game:GetDescendants()) do
            if v:IsA("BasePart") and not v:IsDescendantOf(game.Players.LocalPlayer.Character) then
                v.Material = Enum.Material.SmoothPlastic
                v.Reflectance = 0
            elseif v:IsA("Decal") or v:IsA("Texture") then
                v:Destroy()
            end
        end
        game.Lighting.GlobalShadows = false
        game.Lighting.FogEnd = 9e9
        setfpscap(300)
        print("✅ تم تحسين الفريمات!")
    end
})

-- رسالة نصيحة من حسن في تبويب حسن
HassanTab:AddLabel("نصيحة من حسن:")
HassanTab:AddLabel("الاوامر اقوى من السكربتات!")

-- تبويب باتشات حسن
local PatchTab = Window:MakeTab({
    Name = "باتشات حسن",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

-- باتش الصمود الكامل ضد الطرد + النت
PatchTab:AddButton({
    Name = "تشغيل باتش صمود كامل ضد الطرد + النت | المطور حسن 👑",
    Callback = function()
        local plr = game.Players.LocalPlayer
        local vu = game:GetService("VirtualUser")

        plr.Idled:Connect(function()
            vu:CaptureController()
            vu:ClickButton2(Vector2.new())
        end)

        print("✅ باتش الصمود الكامل ضد الطرد + النت مفعل!")
    end
})

-- باتش 9000 ساعة صمل بلا انقطاع
PatchTab:AddButton({
    Name = "تشغيل باتش 9000 ساعة صمل بلا انقطاع | المطور حسن 👑",

Callback = function()
        spawn(function()
            while true do
                wait(60)
                game:GetService("Players").LocalPlayer.Idled:Connect(function()
                    local vu = game:GetService("VirtualUser")
                    vu:CaptureController()
                    vu:ClickButton2(Vector2.new())
                end)
            end
        end)
        print("✅ باتش 9000 ساعة صمل بلا انقطاع مفعل!")
    end
})

-- باتش صمود ضد AFK
PatchTab:AddButton({
    Name = "تشغيل باتش صمود ضد AFK | المطور حسن 👑",
    Callback = function()
        local vu = game:GetService("VirtualUser")
        game.Players.LocalPlayer.Idled:Connect(function()
            vu:CaptureController()
            vu:ClickButton2(Vector2.new())
        end)
        print("✅ باتش صمود ضد AFK مفعل!")
    end
})

-- تبويب تحسين الضغط والاداء
local OptimizeTab = Window:MakeTab({
    Name = "تحسين الضغط والاداء",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

OptimizeTab:AddButton({
    Name = "تشغيل تحسين الضغط (تقليل الجودة) | المطور حسن 👑",
    Callback = function()
        -- واجهة GUI
        local Players = game:GetService("Players")
        local player = Players.LocalPlayer

        local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
        gui.Name = "PressureOptimizer"

        local textLabel = Instance.new("TextLabel", gui)
        textLabel.Size = UDim2.new(1, 0, 0, 40)
        textLabel.Position = UDim2.new(0, 0, 0, 0)
        textLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        textLabel.BackgroundTransparency = 0.4
        textLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
        textLabel.Font = Enum.Font.SourceSansBold
        textLabel.TextSize = 24
        textLabel.TextStrokeTransparency = 0.5
        textLabel.Text = "🛑 ضغط مرتفع - تم تقليل الجودة"
        textLabel.ZIndex = 9999

        -- تقليل الجودة لتحسين الضغط
        settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
        workspace.StreamingEnabled = true
        settings().Rendering.EagerBulkExecution = false

        -- تعطيل الظلال والمؤثرات الثقيلة
        game:GetService("Lighting").GlobalShadows = false
        game:GetService("Lighting").FogEnd = 100000
        game:GetService("Lighting").Brightness = 1

        -- تعطيل تفاصيل كثيرة
        for _, desc in pairs(workspace:GetDescendants()) do
            if desc:IsA("Texture") or desc:IsA("Decal") then
                desc:Destroy()
            end
        end

        print("✅ تم تقليل الجودة لتحسين الضغط")
    end
})

-- تبويب جلادهم مع نصائح الجوال
local AdviceTab = Window:MakeTab({
    Name = "جلادهم + نصايح",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

AdviceTab:AddLabel("نصائح جلادهم لتعزيز الصمل والجوال:")
AdviceTab:AddLabel("1. يوم تحطه تشحنه، انزله تحت شوي لتبريد أفضل.")
AdviceTab:AddLabel("2. شغل شاشة تحت وخلفية ورا حتى تبقى حرارة الجهاز معتدلة.")
AdviceTab:AddLabel("3. جيب كيبل شحن طويل وخذ مداخل إضافية عشان تحطه يم الراوتر.")
AdviceTab:AddLabel("4. خلي الجهاز قريب من الراوتر لمدة 5 دقايق، بعدين ابعده 5 دقايق.")
AdviceTab:AddLabel("5. امسح كل الصور والفيديوهات اللي مالها فايدة لتخفيف الذاكرة.")
AdviceTab:AddLabel("6. صفّي ذاكرة التخزين المؤقت والذاكرة العشوائية من وقت للثاني.")
AdviceTab:AddLabel("7. استخدم وضع الطيران إذا ما تحتاج نت لتقليل استهلاك البطارية.")
AdviceTab:AddLabel("8. خليك دايمًا على تحديث الجهاز وسوّ تحديثات النظام.")
AdviceTab:AddLabel("9. اغلق كل التطبيقات اللي تشتغل بالخلفية أثناء الصمل.")
AdviceTab:AddLabel("10. خلي الجوال على وضع توفير الطاقة أو وضع الأداء المتوازن.")

print("✅ تم تحميل السكربت كامل مع كل التبويبات والباتشات والنصايح | المطور حسن 👑")
