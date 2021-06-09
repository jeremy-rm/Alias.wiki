Display your current AvA rewards tier and progress towards the next tier.

```
/alias add mytier script CHAT_SYSTEM:AddMessage(zo_strformat("Current Rewards Tier: <<1>>, Next Tier Progress: <<2>> of <<3>>", GetPlayerCampaignRewardTierInfo(GetCurrentCampaignId())))
```