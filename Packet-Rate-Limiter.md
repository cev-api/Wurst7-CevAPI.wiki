### Packet Rate (Limiter)
- Monitors outgoing packets per seconds and shows it in the hack list
- Token-bucket limiter queues excess packets based on your chosen limit
- Keep-alive packets bypass the limiter so server still sees you being there
- Queue flushing runs every tick and sends packets in order while respecting your limit

---

Parent: [[What's new in this fork?|Whats-new-in-this-fork]]
