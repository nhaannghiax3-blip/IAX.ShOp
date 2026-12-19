# IAX.ShOp
IAX.ShOp Roblox Scripts
local Rayfield = loadstring(game:HttpGet(
    "https://sirius.menu/rayfield"
))()

local Window = Rayfield:CreateWindow({
    Name = "IAX.ShOp | Blox Fruits",
    LoadingTitle = "IAX.ShOp",
    LoadingSubtitle = "Premium Hub",
    ConfigurationSaving = {
        Enabled = false
    }
})

local Farm = Window:CreateTab("Auto Farm", 4483362458)
local Boss = Window:CreateTab("Boss", 4483362458)
local Teleport = Window:CreateTab("Teleport", 4483362458)
local Fruit = Window:CreateTab("Fruit", 4483362458)
local Player = Window:CreateTab("Player", 4483362458)

Farm:CreateButton({
    Name = "Thông tin Auto Farm",
    Callback = function()
        Rayfield:Notify({
            Title = "IAX.ShOp",
            Content = "Auto Farm chưa được kết nối",
            Duration = 4
        })
    end
})

Boss:CreateButton({
    Name = "Thông tin Boss",
    Callback = function()
        Rayfield:Notify({
            Title = "IAX.ShOp",
            Content = "Boss Hunter chưa được kết nối",
            Duration = 4
        })
    end
})

Rayfield:Notify({
    Title = "IAX.ShOp",
    Content = "Giao diện đã khởi tạo!",
    Duration = 5
})
