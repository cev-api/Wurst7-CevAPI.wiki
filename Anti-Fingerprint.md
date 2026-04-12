### Anti-Fingerprint
- Detects and stops resource-pack fingerprinting. 
  - Basic protections are already enabled by default.
- Policies: Observe (vanilla prompt + log), BlockLocal (decline private/LAN), BlockAll (decline all), SandboxAll (server sees fail; client saves copy). 
- Detects burst requests (N in M ms) with toasts; supports host whitelist. 
- Cache defenses: clear before download and per-session cache isolation. 
- Sandbox: optional auto-extract of resource-packs for inspection. 
- Telemetry: toast verbosity + audit log (host/IP/URL/UUID/required, cache/sandbox paths). 
- Access via Other → Anti-Fingerprint, Wurst Options, and Multiplayer/Server Finder buttons. 

![AntiFingerprint](https://i.imgur.com/b6VgF2K.png)

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
