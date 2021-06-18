This will set an event to display a line in the chat window whenever you gain or lose rapport with your companion.

> You have lost 1 rapport with Mirri Elendis: 780/5500 (14%)

```
/alias add comprp script EVENT_MANAGER:RegisterForEvent(aliascomprp, EVENT_COMPANION_RAPPORT_UPDATE, function(e, c, r1, r2) d("You have "..(r1 > r2 and "lost " or "gained ")..math.abs(r2 - r1).." rapport with "..string.sub(GetCompanionName(c), 1, -3)..": "..r2.."/"..GetMaximumRapport().." ("..math.floor(r2 / GetMaximumRapport() * 100).."%)") end)
```

```
/alias add uncomprp script EVENT_MANAGER:UnregisterForEvent(aliascomprp, EVENT_COMPANION_RAPPORT_UPDATE)
```