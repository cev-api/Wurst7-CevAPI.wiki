### BookBot
- Based on the hack of the same name in Meteor. Needed for BundleDupe.
- Auto-writes (optional sign) writable Books for high-entropy NBT or spam purposes.
- Modes
  - Random: random chars (supports `ASCII`, `UTF8`, and `PAPER_MC` profiles)
  - File: from .txt (word-wrap)
- Settings
  - Pages / Characters slider / delay
  - Sign + title + append count
  - File + word-wrap
- Fixed the 296 KB NBT issue by writing `WrittenBookContent` directly into the held book before sending the edit packet.
- Fixed random/signing state so unsigned written books are not incorrectly reused after signing is turned off.

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
