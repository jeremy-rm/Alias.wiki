This will add a highly visible floating icon above the head of your current group leader.

```
/alias add markleader script EVENT_MANAGER:RegisterForEvent(aliasmarkleader, EVENT_PLAYER_ACTIVATED, function() SetFloatingMarkerInfo(MAP_PIN_TYPE_GROUP_LEADER, 32, "/esoui/art/progression/health_points_frame.dds") end); SetFloatingMarkerInfo(MAP_PIN_TYPE_GROUP_LEADER, 32, "/esoui/art/progression/health_points_frame.dds")
```

And to remove the marker...

```
/alias add unmarkleader script EVENT_MANAGER:UnregisterForEvent(aliasmarkleader, EVENT_PLAYER_ACTIVATED); SetFloatingMarkerInfo(MAP_PIN_TYPE_GROUP_LEADER, 0, "")
```

Note: `/alias autoexec markleader` will make sure the marker always appears, even after you've quit and come back.