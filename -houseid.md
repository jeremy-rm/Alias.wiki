# /houseid

This alias will display a list of every player home currently in-game in the format `ID: NAME (ZONE)`

```
/alias add houseid script for id=1,100 do house=GetCollectibleName(GetCollectibleIdForHouse(id)); if house ~= "" then CHAT_SYSTEM:AddMessage(zo_strformat("<<1>>: <<2>> (<<3>>)", id, house, GetZoneNameById(GetParentZoneId(GetHouseZoneId(id))))) end end
```