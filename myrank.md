Display your current AvA rank and progress to the next rank.

```
/alias add myrank script CHAT_SYSTEM:AddMessage(GetUnitName("player")..zo_strformat("\n- <<t:1>> (<<2>>/50)\n- Grade: <<3>> of <<4>> points\n- Rank: <<5>> of <<6>> points", string.lower(ZO_CampaignAvARankName:GetText()), ZO_CampaignAvARankRank:GetText(), GetAvARankProgress(GetUnitAvARankPoints("player"))))
```