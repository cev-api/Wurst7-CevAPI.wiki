### SpearAssist
- Boost Modes:
  - Dash - While charging with your right click you can boost yourself forward a specific distance with your left click creating a velocity based attack.
  - Hold - While charging you are constantly boosting forward whenever you press the left click.
- Your player can optionally stay grounded when boosting as to avoid flying off into the distance on each attack.
- Allow reverse toggle lets you hold S/back while attacking to flip boosts so they launch you backward instead.
- Highlighting: You can highlight near and far entities within your attack range. Near meaning the distance you can jab at them and far the distance you can charge at them. Default set to 7 for near and 8.5 blocks for far.
- Your charge is automatically and constantly resumed (no cooldown) so you can forever hold right click. It will be noisy but even if the spear is pointed down you will still be able to attack. 
- You can optionally allow aim assist to work whilst holding right click or stay on while spear is being used.
- Auto Attack, your jab attack will continue to auto hit once the cooldown has expired so long as you're hitting an entity.
- Auto alignment flys you up or down to match the level of your target when AimAssist is enabled
- Extended AimAssist range (Max 128 Blocks) while using SpearAssist
- Added AimAssist lock-on whilst using spear
- Uses kinetic-weapon timing so charge refreshing is more reliable.
- Spear charging no longer interferes with interactive blocks

![Spear](https://i.imgur.com/H5cxfDq.png)

#### SpearKill Mode

- Enabled only when Mode = SpearKill; Assist behavior and settings are disabled.
- Locks a target in a tight aim cone while you’re charging a spear.
- Lunge mode: waits for charge time, aims at the target, then applies a forward velocity burst.
- Blink mode: buffers movement packets while charging, then flushes them for a “teleport‑like” burst.
  - Able to slowly walk at a target and have it deal maximum velocity damage
- Optional extras: blink distance boost, height‑based aiming, and target list filtering.

Credits to [Trouser-Streak](https://github.com/etianl/Trouser-Streak/blob/main/src/main/java/pwn/noobs/trouserstreak/modules/SpearKill.java) for the inspiration.

![Spear](https://i.imgur.com/zJlR3Vz.png)

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]  
Children: [[SpearKill Mode|SpearKill-Mode]]
