### Anticheat Detector
- Watches server behavior and packets to estimate if anti-cheats are present and active
- Flags the likely protection so you know which hacks might be risky to use
- Setback Detection, tracks sudden position corrections/teleports that indicate that the server rejected your hack and automatically disables it.
  - Works independantly of Anticheat Detector
- Anti-ESP Detection:
  - Detects suspicious anti-ESP behavior world-wide based on packet patterns (rapid block swaps, high update bursts and delayed block-entity reveals)
  - Noise handling for fluid/air transitions
  - Will be able to detect anti-xray traffic as well but will likely trigger burst signals
  - Added Anti-ESP detection specifically to ChestESP and Search in addition to global detection to avoid any false positives

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
