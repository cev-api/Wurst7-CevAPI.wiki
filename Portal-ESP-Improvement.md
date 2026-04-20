### Portal ESP Improvement
- Added Broken Nether Portal detection with its own controls:
  - Find broken nether portals
  - Allow complete unlit portals
  - Exclusions: crying obsidian, chests, magma, lava, netherrack, gold blocks
  - Uses confidence-based shape analysis for broken frames (including heavily damaged remnants), with chunk-based scanning like normal PortalESP.
- Centered tracer lines for grouped portal structures (Nether Portal, End Portal, End Portal Frame, Broken Nether Portal).
- Radius/area and relevant settings changes trigger immediate rescan.
- Optional discovery alerts (sound/chat) and adjustable tracer line thickness (+ tracer flash).

![BrokenPortals](https://i.imgur.com/DjUXBZa.png)

---

Parent: [[What's changed or improved in this fork?|Whats-changed-or-improved-in-this-fork]]
