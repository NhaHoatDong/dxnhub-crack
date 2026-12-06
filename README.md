# DXN Hub Crack

I cracked this in about two minutes.

The key system really wasn't much of a challenge. If you're charging people for scripts, at least make sure the product is worth paying for.

I've uploaded the source for the DXN Hub scripts here. The scripts are the same as the originals, with the UI library being the only part I've changed.

I'm sharing this because I don't think people should be paying for something that's being sold like this.

**I wouldn't recommend buying DXN Hub.**

## To everyone else

Feel free to skid whatever you want from DXN Hub. Take their scripts, rip apart the source, reuse whatever you find, I genuinely don't give a shit. It's all here. Do whatever you want with it.

## To the owners of DXN Hub

Honestly, do better. Your key system is a joke, your scripts aren't worth the price, and apparently it takes less time to crack your protection than it does to make an account.

Update your key system, fix your scripts and stop charging people for something you clearly haven't put enough effort into.

Your source is public now. Maybe take this as a wake-up call.

---

## Scripts

This repository currently includes:

- **PS99** - the main Pet Simulator 99 script.
- **Booth Sniper** - scans Trading Plaza booths for listings that match your settings.
- **Booth Seller** - manages booth listings using your configuration.

## How to use

Use the scripts like you normally would, but load them with the URLs below instead of the original loaders.

### 1. PS99

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/ps99", true))()
```

### 2. Booth Sniper

Set your options before running the loader.

```lua
_G.DXNHubBoothsSniperSettings = {
    MinimumGems = 0,
    MaxSpend = 0,

    Items = {
        -- {Class = "Class_Name", Item = "Item_Name", Tier = nil, Shiny = nil, PercentageProfit = 0, MaxInInventory = 1},
    },

    Extras = {
        ["GargantuanPet"] = {{
            Enabled = false,
            Tier = nil,
            Shiny = nil,
            MaxPrice = 0,
            PercentageProfit = 0,
            BlackList = {}
        }},

        ["TitanicPet"] = {{
            Enabled = false,
            Tier = nil,
            Shiny = nil,
            MaxPrice = 0,
            PercentageProfit = 0,
            BlackList = {}
        }},

        ["HugePet"] = {{
            Enabled = false,
            Tier = nil,
            Shiny = nil,
            MaxPrice = 0,
            PercentageProfit = 0,
            BlackList = {}
        }},

        ["ExclusivePet"] = {{
            Enabled = false,
            MaxPrice = 0,
            PercentageProfit = 0,
            BlackList = {}
        }},

        ["AnyItem"] = {{
            Enabled = false,
            Tier = nil,
            MaxPrice = 0,
            PercentageProfit = 0,
            BlackList = {}
        }},
    },

    CustomExtras = {},

    ServerHop = {
        Enabled = false,
        Type = "Both", -- "Both" | "Normal" | "Pro"
        SecondsPerServer = 10,
    },

    Webhook = {
        Enabled = false,
        WebhookURL = "",
    },
}
```

Load the Booth Sniper:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/booth%20sniper%20crack", true))()
```

### 3. Booth Seller

Set your options before running the loader.

```lua
_G.DXNHubBoothSettings = {
    Items = {
        {Item = "Crystal Key", Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 2, BlackList = {}},

        -- {Item = "Huge Mimic", Enabled = true, Tier = nil, Shiny = nil, PercentageProfit = 10, BlackList = {}},
        -- {Item = "Titanic Cat", Enabled = true, Tier = 1, Shiny = nil, Price = 500000000, BlackList = {}},
    },

    Extras = {
        ["GargantuanPet"] = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["TitanicPet"] = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["HugePet"] = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 1, BlackList = {}}},
        ["ExclusivePet"] = {{Enabled = false, Tier = nil, Shiny = nil, PercentageProfit = 5, BlackList = {}}},
        ["AnyItem"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
    },

    CustomExtras = {
        -- ["MiscItems"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Hoverboards"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Enchants"] = {{Enabled = false, Tier = nil, PercentageProfit = 5, BlackList = {}}},
        -- ["CardItems"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
        -- ["Eggs"] = {{Enabled = false, PercentageProfit = 5, BlackList = {}}},
    },

    ServerHop = {
        Enabled = true,
        Type = "Normal", -- "Normal" / "Pro" / "Both"
        Time = 10,       -- Minutes between hops
    },

    Webhook = {
        Enabled = false,
        WebhookURL = "",
    },

    AutoClaimMail = true, -- Optional, defaults to true
}
```

Load the Booth Seller:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/hello12339/dxnhub-crack/refs/heads/main/booth%20seller", true))()
```

Make sure `_G.DXNHubBoothSettings` is configured before you load the Seller. Use the no-key version of the loader.

---

## A few notes

- The settings tables go **before** their matching loadstring.
- Leave a category's `Enabled` value as `false` if you don't want that category active.
- The Sniper and Seller have separate settings tables. Don't mix them up.
- Webhooks are optional. Leave `Enabled = false` if you aren't using one.
- Check your settings before running either booth script.

## Repository files

```text
dxnhub-crack/
├── ps99
├── booth sniper crack
├── booth seller
└── README.md
```

---

If you're charging people for scripts, the least you can do is make sure they're worth the price. That's pretty much the point of this repository.
