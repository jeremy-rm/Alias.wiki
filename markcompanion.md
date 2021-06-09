This will add a highly visible floating icon above the head of your current companion.

```
/alias add markcompanion script EVENT_MANAGER:RegisterForEvent(aliasmarkcompanion, EVENT_COMPANION_ACTIVATED, function() SetFloatingMarkerInfo(MAP_PIN_TYPE_ACTIVE_COMPANION, 32, "/esoui/art/progression/stamina_points_frame.dds") end); SetFloatingMarkerInfo(MAP_PIN_TYPE_ACTIVE_COMPANION, 32, "/esoui/art/progression/stamina_points_frame.dds")
```

And to remove the marker...

```
/alias add unmarkcompanion script EVENT_MANAGER:UnregisterForEvent(aliasmarkcompanion, EVENT_COMPANION_ACTIVATED); SetFloatingMarkerInfo(MAP_PIN_TYPE_ACTIVE_COMPANION, 0, "")
```

Note: `/alias autoexec markcompanion` will make sure the marker always appears, even after you've quit and come back.