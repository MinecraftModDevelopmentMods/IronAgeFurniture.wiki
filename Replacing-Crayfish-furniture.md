These instructions cover **MrCrayfish's Furniture Mod (CFM) 4.1.2** and **Iron Age Furniture 0.5.1.110021** on Minecraft 1.10.2. If your world has furniture outside the list below, you can keep both mods installed.

## Try one chair first

With both mods installed, put one wooden Crayfish chair in the crafting grid on its own. You get one [Classic Chair](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Chairs-and-stools) in the same wood. This works for oak, spruce, birch, jungle, acacia and dark oak.

The `CFM_CONVERSION_RECIPES` option enables this recipe by default. Crafting a chair only changes that item. You can try it without converting anything in the world.

## Which furniture has a replacement?

| Crayfish furniture | Iron Age Furniture replacement |
| --- | --- |
| Wooden chair | Classic Chair of the same wood |
| Bench | Oak Bench without a back |
| Wooden cabinet | Cabinet of the same wood |
| Kitchen cabinet | Oak Cabinet, with the original 15 slots preserved |
| Wall cabinet | Oak Half Cabinet, with the original nine slots preserved |
| Wooden bedside cabinet | Bedside Cabinet of the same wood, with the original nine slots in the upper drawer |
| Wooden dining table | Dining Table of the same wood |
| Wooden coffee table | Low Table of the same wood |
| Placed or packed crate | Dark oak Shipping Crate with contents and seal |
| Candle | One lit floor Candle per placed block, or one Candle per saved item |

Cabinets stay in position with their handles facing the original direction. The extra slots in an expanded cabinet and the new lower bedside drawer start empty. The Crayfish bench, kitchen cabinet and wall cabinet have no wood variants, so their replacements use oak.

## Converting a world with both mods installed

**Stop the game or server and back up the whole world first.** Test on a copy with the same mods and configuration. Include a room with full cupboards and a mix of furniture you want to keep and replace.

1. Install Iron Age Furniture and Skys Furniture Core alongside CFM. Make sure the replacement furniture types are enabled.
2. Open `config/ironagefurniture.cfg` for the instance that hosts the world. In `options`, set `FORCE_CFM_FURNITURE_CONVERSION` to `true`. For chairs alone, leave that setting off and set `FORCE_CFM_CHAIR_CONVERSION` to `true`. Both switches default to `false`.
3. Start the copy and visit each area. Furniture converts **as chunks load**. Visiting one house won't convert a distant village.
4. Check the cupboard fronts, items in each inventory slot, upper bedside drawers and packed crates. Save, exit and reload the copy to check again.

Turning a switch off stops further forced conversions. To undo changes already saved, restore the backup.

## If CFM has already been removed

Iron Age Furniture attempts to recover the supported missing blocks and item stacks automatically, even with both force switches off. The chair recipe setting is independent of this recovery.

Other Crayfish blocks and items may have no replacement. If items inside a cupboard belong to a missing mod, their saved data can remain in the cupboard even though they are unavailable in game. Keep the container and your backup until you have checked it with the original item mod present. Avoid saving over your only copy of a world with missing content.

[Other mods and settings](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Other-mods-and-settings) · [Cabinets and drawers](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Cabinets-and-drawers) · [Shipping Crates](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki/Crates-and-barrels)
