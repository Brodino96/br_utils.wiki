***

# Config

***



### isStaff `[table]`
_These are the settings for the check made by the server export: `exports["br_utils"]:isStaff(id)`_
* enable `[boolean]`
  * _Whenever the export should be registered or not_
* type `[string]`
  * _The type of check it should execute_
* values `[table]`
  * _The actual value it should compare during the check_  

## Player
### disableHeadshot `[boolean]`
_Disables the playerPed from suffering critical hits on the head (it will apply the same damage as if he got hit on the chest)_

### disableHatDrop `[boolean]`
_Disables the playerPed from dropping his hat when getting hit by melee_

### disableIdleCamera `[boolean]`
_Stops the game from enabling the idle camera after being inactive for a while_


## Vehicle
### disableAutoHelment `[boolean]`
_Disables the playerPed from automatically wearing a random helmet while standing still on a bike or bicycle_

### disableTurbulence `[boolean]`
_Disables the air turbolence while piloting planes and elicopters_

## Weapon
### damage `[table]`
* enable `[boolean]`  
_If the script should overwrite the current weapon damages with the ones in the values table_
* values `[table]`  
_An array containing a list of all the weapons that should have the damage overwritten and the damage it should be replaced to_

***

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
_This is a snippet from `playerAttributes.lua`_

***

### playerLoaded `"br_utils:playerLoaded"`
* vehicle `[integer]`
  * _Holds the vehicle handle as a variable_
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
_This is a snippet from `playerAttributes.lua`_

***

### onVehicleChange `"br_utils:onVehicleChange"`
* Gets triggered whenever the player changes the vehicle is in
* Usage example:
```lua
local function disableTurbulence(veh)

    local vehType = GetVehicleType(veh)

    if vehType == "heli" then
        SetHeliTurbulenceScalar(veh, 0.0)
        SetHelicopterRollPitchYawMult(veh, 0.0)
        Debug.info("Helicopter turbolence set to 0")
    end

    if vehType == "plane" then
        SetPlaneTurbulenceMultiplier(veh, 0.0)
        Debug.info("Plane turbolence set to 0")
    end
end

if Config.vehicles.disableTurbulence then
    AddEventHandler("br_utils:onVehicleChange", disableTurbulence)
end
```
_This is a snippet from `airTurbulence.lua`_


***

