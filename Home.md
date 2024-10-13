# Documentation

## Client [events]

***

### onPedChange `"br_utils:onPedChange"`
* Gets triggered whenever the `PlayerPedId()` of the current client is changed  
* Usage example:
```lua
local function setAttributes()
    local playerPed = PlayerPedId()
    SetPedSuffersCriticalHits(playerPed, (not Config.player.disableHeadshot))
    SetPedCanLosePropsOnDamage(playerPed, (not Config.player.disableHatDrop), 0)
    SetPedConfigFlag(playerPed, 35, (not Config.player.disableAutomaticHelmet))
end

RegisterNetEvent("br_utils:onPedChange")
AddEventHandler("br_utils:onPedChange", setAttributes)
```
This is a snippet from `playerAttributes.lua`

***

### playerLoaded `"br_utils:playerLoaded"`
* An internal event that gets triggered whenever the player is considered loaded by the main framework
* Usage example:
```lua
local function setAttributes()
    local playerPed = PlayerPedId()
    SetPedSuffersCriticalHits(playerPed, (not Config.player.disableHeadshot))
    SetPedCanLosePropsOnDamage(playerPed, (not Config.player.disableHatDrop), 0)
    SetPedConfigFlag(playerPed, 35, (not Config.player.disableAutomaticHelmet))
end

RegisterNetEvent("br_utils:playerLoaded")
AddEventHandler("br_utils:playerLoaded", setAttributes)
```
This is a snippet from `playerAttributes.lua`