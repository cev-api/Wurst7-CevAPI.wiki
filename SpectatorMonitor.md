### SpectatorMonitor

- Detects when players enter or leave spectator mode based on tablist gamemode changes.
- Chat alerts and sound alerts are independently toggleable.
- Selectable alert sound (note block variants) and adjustable alert volume (0-200%).
- Optional self-ignore so your own gamemode changes don't trigger alerts.
- Optional staff alerts when known staff names appear in tablist.
- Staff names are loaded from:
  - `.minecraft/wurst/staff/global.txt`
  - `.minecraft/wurst/staff/<server>.txt`
  - One name per line (`#` comments supported, case-insensitive matching).
- Can also monitor visible player entities that are missing from the tab list.
- Better distinguishes actual tab/spectator changes from noisy entity state.

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
