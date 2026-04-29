## NiceWurst Variant (Cheat-Free Build)

![Nice](https://i.imgur.com/Yd5er9y.png)

This fork now ships with [NiceWurst](https://github.com/cev-api/NiceWurst), a non-cheating configuration you can build from the same source by passing ```-Pnicewurst=1``` at build (or setting NICEWURST=1 as an env var). 

### The NiceWurst profile:

- Keeps only the utility/survival hacks listed in ```src/main/java/net/wurstclient/nicewurst/NiceWurstModule.java``` (edit the allowlist there if you want to add or remove features);
- Removes combat/duplication/exploit hacks entirely and forces all ESP overlays to respect walls, so you can't see entities through blocks;
hides the Alt Manager, Anti-Fingerprint UI, X-Ray block editor, and other “grey-area” tools;
- Rebrands the mod (jar name, mod id, HUD, links) to “NiceWurst 7” and stores data in .minecraft/nicewurst/ so it never touches your regular Wurst profile.

Build without the flag to get the full CevAPI experience; build with the flag for a genuinely cheat-free alternative.

### NiceWurst In-Game Screenshot
![NiceWurst](https://i.imgur.com/DhhqLX9.png)

---

Parent: [[Wurst Client v7.53.1 (MC26.1.2) - Modified by CevAPI|Wurst-Client-v7531-MC2611-Modified-by-CevAPI]]  
Children: [[The NiceWurst profile:|The-NiceWurst-profile]] | [[NiceWurst In-Game Screenshot|NiceWurst-In-Game-Screenshot]]
