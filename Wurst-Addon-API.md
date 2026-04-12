## Wurst Addon API

This Wurst fork now supports Meteor-style addons through a custom entrypoint using Fabric.

- Entrypoint key: `wurst`
- Entrypoint class type: `net.wurstclient.addons.WurstAddon`
- Registration API:
  - `addHack(Hack hack)`
  - `addCommand(Command command)`
  - `addOtherFeature(OtherFeature feature)`

Minimal example:

```java
public final class MyAddon extends WurstAddon
{
	@Override
	public void onInitialize()
	{
		addHack(new MyHack());
		addCommand(new MyCommand());
	}
}
```

`fabric.mod.json` entrypoint example:

```json
"entrypoints": {
  "wurst": ["com.example.addon.MyAddon"]
}
```

A ready-to-publish starter project is included here: [https://github.com/cev-api/Wurst-Addon-Template](https://github.com/cev-api/Wurst-Addon-Template)


---

---

Parent: [[Wurst Client v7.53.1 (MC26.1.1) - Modified by CevAPI|Wurst-Client-v7531-MC2611-Modified-by-CevAPI]]
