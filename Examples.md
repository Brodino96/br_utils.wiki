# onPedChange
With this I can disable the headshot on players even if they change ped (using scripts like `vMenu`)
```lua
RegisterNetEvent("br_framework:onPedChange")
AddEventHandler("br_framework:onPedChange", function ()
    SetPedSuffersCriticalHits(PlayerPedId(), false)
end)
```