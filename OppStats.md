### OppStats
- Tracks players per server and writes persistent profiles to `wurst/oppstats/<server>.json`.
- Tracks online and historical players with join count, last join, last leave, and last seen timestamps.
- Captures live combat profile data: ping, gamemode, distance, health, absorption, armor value, and full equipment snapshot.
- Tracks per-slot equipment changes (main hand, off hand, armor) and stores recent observed items with timestamps.
- Parses enchantments from standard enchants, stored enchants, and lore-derived enchant text.
- Keeps an event timeline (join/leave and major equipment changes) for each player profile.
- Includes a dedicated UI with clipboard export and optional NPC/lobby-bot filtering.

![Stats](https://i.imgur.com/0fiFdEh.png)

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
