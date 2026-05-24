### FakeLag

- Holds back movement packets in short bursts to desync your visible position from server timing.
- Modes:
  - `Constant`: always queues movement packets while active.
  - `Dynamic`: queues only when enemies are nearby (within configured range).
- Configurable delay (`Delay`) and post-flush recovery window (`Recoil time`).
- Optional `Flush on attack` to instantly release queued packets when attacking/swinging.
- Shows queued packet count in the hack list while active.

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
