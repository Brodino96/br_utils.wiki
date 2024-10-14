# Config

***

### player.disableHeadshot `[boolean]`
* Disables the playerPed from suffering critical hits on the head (it will apply the same damage as if he got hit on the chest)

### player.disableHatDrop `[boolean]`
* Disables the playerPed from dropping his hat when getting hit by melee

### player.disableAutomaticHelment `[boolean]`
* Disables the playerPed from automatically wearing a random helmet while standing still on a bike or bicycle

### player.disableIdleCamera `[boolean]`
* Stops the game from enabling the idle camera after being inactive for a while



# Client

***

## Events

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

***

