# FAQ


## Why does the respawn timer not whow up in normal battlegrounds?
Because the time until revival is not consistant in normal battlegrounds, therefore it only shows up in rated where the res timer is always around 26 seconds.

## How does the target calling work?
it works via the raid target icons, you can set the addon to notifiy you when a new enemy is targeted with the skull icon, you can also enable an option in the rbg settings which automatically marks your current target with the skull icon.
When the automatic target marking option is set the addon will mark your current target in the following cases:
* You are the groupleader and there is no assistent in the group
* You are a assistent

Its recommended to use this automatic target marking option when you are the main target caller in the raid, in case you die another person can take over and set raid marks manually, this way the other raidmembers will get notified when there is a new target.

## How does the custom macro work?
lets say you want to write a macro to cast cyclone on the enemy player,
      you can achieve this with the following macro:
```
//targetexact %n
/cast cyclone
/targetlasttarget
```
This will target the player using /targetexact (%n will get substituted by the playername by BGE) cast cyclone on him and target your previous target.

## How does the version check work?
Simply type /bgev into the chat.