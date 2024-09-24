# Client

***

## Events

* ### onPedChange `"br_utils:onPedChange"`
  * Gets triggered whenever the `PlayerPedId()` of the current client is changed
  * Example:
```lua
local function removeCriticalHits()
    SetPedSuffersCriticalHits(PlayerPedId(), (not Config.disableHeadshot))
end

RegisterNetEvent("br_utils:onPedChange")
AddEventHandler("br_utils:onPedChange", removeCriticalHits)
```

***