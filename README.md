# Nextron Framework (NXT)

**Moderní framework pro Roblox inspirovaný ox_lib/ox_target z FiveM**

## 🚀 Funkce

- **NXT_Core** - Jádro frameworku s verzováním a export registry
- **NXT_Lib** - Notify systém, menu a export funkce
- **NXT_Target** - Interakční systém s ProximityPrompt/raycast
- **Automatické verzování** - Kontrola aktualizací z GitHub

## 📦 Instalace

1. Stáhněte všechny soubory z tohoto repository
2. Umístěte je do správných složek ve vašem Roblox projektu:
   - `ReplicatedStorage/` - NXT_Core, NXT_Lib, NXT_Target
   - `ServerScriptService/` - NXT_Server
   - `StarterPlayerScripts/` - NXT_Example

## 🔧 Použití

```lua
local NXT_Lib = require(game.ReplicatedStorage:WaitForChild("NXT_Lib"))
local NXT_Target = require(game.ReplicatedStorage:WaitForChild("NXT_Target"))

-- Registrace exportu
NXT_Lib.registerExport("openShop", function(player)
    NXT_Lib.openMenu("Obchod", {
        {label = "Koupit jídlo", id = "food"},
        {label = "Koupit pití", id = "drink"}
    }, function(choice)
        print("Player chose:", choice)
    end)
end)

-- Vytvoření targetu
local part = workspace:WaitForChild("ShopCounter")
NXT_Target.createTarget(part, {
    id = "shop1",
    label = "Otevřít obchod",
    export = { name = "openShop" }
})
```

## 📋 Struktura

```
nextron-framework/
│ README.md
│ LICENSE
│ version.json
│
├─ ReplicatedStorage/
│   ├─ NXT_Core.lua      (ModuleScript)
│   ├─ NXT_Lib.lua       (ModuleScript)
│   └─ NXT_Target.lua    (ModuleScript)
│
├─ ServerScriptService/
│   └─ NXT_Server.lua    (Script)
│
└─ StarterPlayerScripts/
    └─ NXT_Example.lua   (LocalScript)
```

## 🔄 Verzování

Framework automaticky kontroluje nové verze na GitHub a upozorní vás v Output konzoli.

## 📄 Licence

MIT License - viz LICENSE soubor