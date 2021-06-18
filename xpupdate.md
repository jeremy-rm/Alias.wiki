```
/alias add xpupdate script EVENT_MANAGER:RegisterForEvent(aliasxpupdate, EVENT_EXPERIENCE_UPDATE, function(e, u, xp, mxp, r) d("xpupdate: " .. u .. ", xp: " .. xp .. ", max: " .. mxp .. ", code: " .. r) end)
```

```
/alias add unxpupdate script EVENT_MANAGER:UnregisterForEvent(aliasxpupdate, EVENT_EXPERIENCE_UPDATE)
```