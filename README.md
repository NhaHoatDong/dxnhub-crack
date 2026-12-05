i cracked this shit in 2 minutes brother
update ur keysys its hot bunz

i uploaded the source of your scripts to my repo, everything is the SAME as from yours, nothing is rewritten except the ui library lmao

dude genuinely if you are going to be selling shit like this please stop
DO NOT BUY ANYTHING FROM DNX HUB, ITS VIBECODED SLOP THAT DOESNT DESERVE TO BE SOLD

how to use:
you use it as normal scripts except you just use my loadstring

ps99 script:
loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/ps99", true))()

booth sniper:
_G.DXNHubBoothsSniperSettings = {
    MinimumGems = 0,
    MaxSpend = 0,

    Items = {
        -- {Class = "Class_Name", Item = "Item_Name", Tier = nil, Shiny = nil, PercentageProfit = 0, MaxInInventory = 1},
    },
    Extras = {
        ["GargantuanPet"] = {{Enabled = false, Tier = nil, Shiny = nil, MaxPrice = 0, PercentageProfit = 0, BlackList = {}}},
        ["TitanicPet"]    = {{Enabled = false, Tier = nil, Shiny = nil, MaxPrice = 0, PercentageProfit = 0, BlackList = {}}},
        ["HugePet"]       = {{Enabled = false, Tier = nil, Shiny = nil, MaxPrice = 0, PercentageProfit = 0, BlackList = {}}},
        ["ExclusivePet"]  = {{Enabled = false, MaxPrice = 0, PercentageProfit = 0, BlackList = {}}},
        ["AnyItem"]       = {{Enabled = false, Tier = nil, MaxPrice = 0, PercentageProfit = 0, BlackList = {}}},
    },
    CustomExtras = {},

    ServerHop = {
        Enabled = false,
        Type = "Both",           -- "Both" | "Normal" | "Pro"
        SecondsPerServer = 10,
    },

    Webhook = {
        Enabled = false,
        WebhookURL = "",
    },
}

loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/booth%20sniper%20crack", true))()

booth seller:
_G.DXNHubBoothSettings = {
    Items = {
        {Item = "Crystal Key", Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 2, BlackList = {}},
        -- {Item = "Huge Mimic", Enabled = true, Tier = nil, Shiny = nil, PercentageProfit = 10, BlackList = {}},
        -- {Item = "Titanic Cat", Enabled = true, Tier = 1, Shiny = nil, Price = 500000000, BlackList = {}},
    },
    Extras = {
        ["GargantuanPet"] = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["TitanicPet"]     = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["HugePet"]        = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 1, BlackList = {}}},
        ["ExclusivePet"]   = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["AnyItem"]        = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
    },
    CustomExtras = {
        -- ["MiscItems"]   = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Hoverboards"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Enchants"]    = {{Enabled = false, Tier = nil, PercentageProfit = 5, BlackList = {}}},
        -- ["CardItems"]   = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Eggs"]        = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
    },
    ServerHop = {
        Enabled = true,
        Type = "Normal", -- "Normal" / "Pro" / "Both"
        Time = 10,       -- minutes between hops
    },
    Webhook = {
        Enabled = false,
        WebhookURL = "",
    },
    AutoClaimMail = true, -- optional, defaults to true
}

-- Then load the seller (use the no-key version you have, not the remote one if that still has a key)
loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/booth%20seller", true))()
