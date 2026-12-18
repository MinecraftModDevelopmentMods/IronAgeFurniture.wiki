## What to install

For Minecraft 1.10.2, use Forge 12.18.3.2511 and put both of these files in the `mods` folder on the client and server.

* [Iron Age Furniture 0.5.1.110021](https://www.curseforge.com/minecraft/mc-mods/ironagefurniture/files/10411113)
* [Skys Furniture Core 0.1.0.110021](https://www.curseforge.com/minecraft/mc-mods/skysfurniturecore/files/10394577)

Core provides the shared furniture behaviour. The furniture and crafting recipes come from Iron Age Furniture. If you're setting up a server, give each player the same mod versions and furniture settings.

> **Using Iron Age Brewing?** If your build requires Iron Age Furniture 0.5.0.110021 exactly, stay on [0.5.0.110021](https://www.curseforge.com/minecraft/mc-mods/ironagefurniture/files/10405572) until you have a Brewing build that accepts 0.5.1.110021. Forge checks this when the game starts.

## Optional additions

| If you have… | Try this |
| --- | --- |
| Biomes O' Plenty, Natura or Forestry | Use a supported wood from the mod in a [furniture recipe](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Crafting-recipes). Match the planks, logs or slabs to the wood you're working with. |
| Immersive Engineering | Look for treated wood furniture. |
| Base Metals | Make [metal sconces](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Candles-and-sconces) from matching nuggets, or put ingots and tools on display. |
| Mineralogy | Right-click an empty sconce with a Rock Salt Lamp. |
| Base Gems, Base Minerals or Modern Metals | Stock [shelves](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Shelf-displays) with gems, minerals or metalwork. |
| MrCrayfish's Furniture Mod | Craft individual wooden chairs into Classic Chairs or [convert supported furniture in a saved world](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Replacing-Crayfish-furniture). |
| [Iron Age Brewing](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki) | Brew and distil drinks, age them in [barrels](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Crates-and-barrels), stock bottle racks and pour drinks at the table. |
| Pam's HarvestCraft with the Iron Age Furniture add-on | Display supported food on shelves and put suitable crops in trays or barrels. With Brewing installed too, try the [HarvestCraft brewing recipes](https://github.com/MinecraftModDevelopmentMods/IronAgeBrewing/wiki/HarvestCraft-recipes). |

## Missing furniture or recipes

Check the **Creative tab** first. Chairs, Benches, Beds, Lighting, Tables and Shelves, Storage and Decorations each have their own tab. Look for an empty sconce if you want a mounted light. You fit its contents after placing it.

If the item is there but the recipe fails, check whether you need slabs or planks, a normal or trapped chest, or a particular carpet colour. If JEI is installed, check the recipe in your pack. For iron sconces, another mod can change the required ingredient from ingots to nuggets.

If an entire family is missing, check `config/ironagefurniture.cfg` with the game or server stopped.

| Section | What to check |
| --- | --- |
| `options` | `GENERATE_` switches for furniture families, such as `GENERATE_CABINETS` and `GENERATE_DINING_CHAIRS` |
| `integration` | The wood or metal mod is installed and the corresponding `INTEGRATION_` switch is enabled |
| `options` | `VANILLA_FOOD_SURFACES` allows [placing food on vanilla blocks](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Tables-and-place-settings#using-a-plank-counter) |
| `options` | The [Crayfish conversion switches](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Replacing-Crayfish-furniture) control world changes separately from chair crafting |

Restart after changing these settings. Back up your world before disabling a furniture family or removing a mod that supplies a wood you've built with.

If you're making an add-on, the [Skys Furniture Core wiki](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki) covers [item displays](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Displaying-items), [produce and dry goods](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Produce-trays-and-dry-goods) and [barrel ageing](https://github.com/MinecraftModDevelopmentMods/SkysFurnitureCore/wiki/Barrels-and-ageing).
