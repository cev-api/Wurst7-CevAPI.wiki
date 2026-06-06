### AutoBuild Improved
- Air-start position support and continued air place for gaps in build
- Template preview shows a ghost of the template which locks in position when freecam is activated
- Placement validation, blocks are only considered done when the world has a non-replaceable block in that position
- Stuck handling, if the strict build order fails it temporarily relaxes the order so it can resume easier
- CTRL (Sprint) bypass, by holding it you can add your own blocks at any time, before during or after the build
- Adjustable confirmation ticks
- Shows block count on crosshair
- Prevents interaction with chests etc
- Added helper methods to enumerate available template names.
- Added template selection by name, making scripted or UI-driven template switching easier.
- Added command plumbing through `AutoBuildCmd`.

---

Parent: [[What's changed or improved in this fork?|Whats-changed-or-improved-in-this-fork]]
