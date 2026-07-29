### AdvancedPacketTool
- Lets you manage packet behavior per packet type (S2C & C2S)
- Supports 3 independent modes: Log, Deny and Delay
- Modes can overlap (Log & Deny Packet A but also Log & Delay Packet B)
- Toggles for enabling modes as well as cycling through packet edit list
- Delay is tick based
- Searchable dual-list UI with select all/none controls
- Setting toggles are key bindable
- Optional ```Show Unknown Packets``` feature to allow ```class_####``` packets
- Inspired by [HelixCraft's Packet Logger](https://github.com/HelixCraft/Fabric-Packet-Logger)
- Map-item packet dumps now include map ID, scale, lock state, decorations, colour patches, and complete map colour buffers.
- Verbose monitoring records chat input and output separately as CHAT-C2S and CHAT-S2C events, including source, message, command classification, and chat kind.
- PacketFirewall and PacketTools now support connection-level packet and chat monitoring while preserving the verbose-monitoring gate.

![PacketTool](https://i.imgur.com/kBEhpuO.png)

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
