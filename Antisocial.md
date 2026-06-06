### Antisocial
- Hooks into the PlayerESP enter/leave detector (even if ESP itself is off) and logs out the instant someone walks into range.
- Reuses AutoLeave's Quit/Chars/SelfHurt modes so you can pick the safest disconnect for your server.
- Can also issue a command instead of the above.
- Toggles AutoReconnect off so you stay gone.
- Perfect for hiding or protecting yourself while AFK farming.
- Able to ignore friends.
- Auto-leave messages now use shared player-detection formatting.
- Disconnect details include the detected player, your position context, relative direction/distance, and detected coordinates.
- Command-mode disconnects now mark expected disconnect context so webhook/unexpected-disconnect handling can distinguish deliberate leaves from real problems.

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
