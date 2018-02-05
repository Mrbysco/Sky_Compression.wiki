**Sky Compression adds Minetweaker/CraftTweaker support.**

## Compressed Rock Grinder
```
mods.sc.compressedrockgrinder.addRecipe(ItemStack output, ItemStack input);
mods.sc.compressedrockgrinder.addRecipe(ItemStack output, ItemStack input, float chance);
mods.sc.compressedrockgrinder.removeRecipe(ItemStack output);
```

## Compressed Cutting Knife
```
mods.sc.compressedknife.addRecipe(ItemStack output, ItemStack input);
mods.sc.compressedknife.removeRecipe(ItemStack output);
```

## Compressed Water Extractor (Extract)
```
mods.sc.compressedwaterextractor.extract.addRecipe(int waterOut, ItemStack output, ItemStack/OreDict input);
mods.sc.compressedwaterextractor.extract.removeRecipe(int waterOut, ItemStack output, ItemStack/OreDict input);
```

## Compressed Water Extractor (Insert)
```
mods.sc.compressedwaterextractor.insert.addRecipe(ItemStack output, ItemStack input, int waterIn);
mods.sc.compressedwaterextractor.insert.removeRecipe(IItemStack output);
```