### TunnelHoleStairESP
- Finds likely player-dug paths and highlights:
  - Vertical shafts
  - Straight tunnels
  - Stair mines
- Additional independent detections:
  - Ladder columns
  - Bubble-column holes
  - Water-filled holes (non-bubble)
- `Detection mode` controls holes/tunnels/stairs; ladder/bubble/water detection has separate toggles.
- `Area` + `Sticky area` control coverage:
  - `Area` = scan radius
  - `Sticky area` = keep previously found results anchored while active scanning still follows your current position
- Performance controls:
  - `Chunks per tick` = scan speed
  - `Scan time budget` = hard CPU cap per tick (main FPS stabilizer)
  - `Refresh interval` = periodic full re-queue of in-range chunks to refresh stale detections
  - `Adaptive movement scan` = automatically tightens scan area and increases near-priority throughput while moving/flying
  - `Nearby priority radius` = always prioritizes chunk scans near your current position
  - `Adaptive movement scan` = automatically tightens scan area and increases near-priority throughput while moving/flying
  - Scan order prioritizes top-down passes to surface detections sooner
- Accuracy controls:
  - `Air only` for stricter shape detection
  - Min/max hole width and depth
  - Min/max tunnel width, height, and minimum tunnel length
  - Stair height/length limits
  - Minimum ladder/bubble/water column heights
  - `Natural wall filter` + `ratio` to reduce cave/worldgen false positives
- Tunnel detection treats torches as passable so lit tunnels don't split.
- Includes per-dimension toggles and separate render colors/styles for holes, tunnels, stairs, ladders, bubble columns, and water holes.
- Heuristic system: strong for route/base hunting, not perfect.

- Inspired by [Trouser-Streak's](https://github.com/etianl/Trouser-Streak/blob/main/src/main/java/pwn/noobs/trouserstreak/modules/HoleAndTunnelAndStairsESP.java) implementation, but heavily improved upon.

![DigDig](https://i.imgur.com/CODK0xp.png)

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
