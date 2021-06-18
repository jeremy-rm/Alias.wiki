This will display a line in the chat window whenever your companion gains experience.

> Mirri Elendis has gained 78xp at level 9: 1109/45200 (2%)

```
/alias add compxp script EVENT_MANAGER:RegisterForEvent(aliascompxp, EVENT_COMPANION_EXPERIENCE_GAIN, function(e, c, l, x1, x2) n=GetNumExperiencePointsInCompanionLevel(l+1); if (x1~=x2) then d(string.sub(GetCompanionName(c), 1, -3).." has gained "..x2-x1.."xp at level "..l..": "..x2.."/"..(n or 0).." ("..math.floor(x2/n*100).."%)") end end)
```

```
/alias add uncompxp script EVENT_MANAGER:UnregisterForEvent(aliascompxp, EVENT_COMPANION_EXPERIENCE_GAIN)
```