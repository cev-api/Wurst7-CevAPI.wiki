### Performance Improvements
- Improved chunk-scan responsiveness across Search, X-ray and other ESP hacks while moving quickly.
- Added Chunk Scan Mode to GlobalToggle which allows for incremental updates rather than full.
- Added search thread priority slider for tuning background scan speed vs CPU usage.
- Optimized Search when using corners only ESP to avoid unnecessary heavy mesh work making detection faster.
- Reduced lag spikes on large scans by using cheaper nearest-result selection paths.
- Added global ESP limiter in GlobalToggle which takes over the shared ESP render and mesh paths
  - Extends update/selection work in ESP hacks not just pure rendering
  - Capped selection is based on nearest-first

---

Parent: [[What's changed or improved in this fork?|Whats-changed-or-improved-in-this-fork]]
