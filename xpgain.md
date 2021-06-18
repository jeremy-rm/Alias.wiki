```
/alias add xpgain script EVENT_MANAGER:RegisterForEvent(aliasxpgain, EVENT_EXPERIENCE_GAIN, function(e, r, l, xp1, xp2, cp) d("xpgain: " .. xp2-xp1 .. "xp, level: " .. l .. ", cp: " .. cp .. ", code: " .. r) end )
```

```
/alias add unxpgain script EVENT_MANAGER:UnregisterForEvent(aliasxpgain, EVENT_EXPERIENCE_GAIN)
```