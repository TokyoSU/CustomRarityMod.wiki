# 1.20.1: Changed from configs to kubejs
**_Other mods rarity is not supported (like avaritia and the cosmic rarity), you wont be able to use them with this mod !_**

# Startup Scripts Only:

If you need minecraft rarity: "minecraft:common", "minecraft:uncommon", "minecraft:rare" and "minecraft:epic".
```
RarityJSEvents.register(event =>
{
// 1) Creating new rarity:
    event.addRarity("raritymod.common", "white") // Check the section (1) below.
    event.addRarity("raritymod.uncommon", "green")

// 2a) Set a rarity to a specific item:
    event.setRarity('minecraft:apple', 'raritymod.uncommon')
    event.setRarity('minecraft:apple', 'minecraft:epic') // <- Using minecraft rarity.

// 2b) if you want a whole mod to have a specific rarity:
   event.setRarityByMod('avaritia', 'minecraft:epic')

// 2c) if you want a tag to have a specific rarity:
   event.setRarityByTag('minecraft:logs', 'raritymod.uncommon')

// 2d) If you want a nbt tag to have a specific rarity:
   event.setRarityByNBT("minecraft:enchanted_book", "{StoredEnchantments:[{id:\"minecraft:sharpness\",lvl:5s}]}", "raritymod.god")

// 2e) if you want all items a specific rarity (other command like setRarity, setRarityByTag or setRarityByMod take priority and will be used before this one):
   event.setDefaultRarity('raritymod.uncommon')
});
```

1) Color is hardcoded to the minecraft formatting: [Formatting_codes](https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fminecraft.fandom.com%252fwiki%252fFormatting_codes) be sure to avoid "material_" color, it could crash the game !

2) you can add translation through kubejs or through kubejs/assets, check the mod for more infos.
translation key is like that:
'rarity.mod_name.rarity_name.name'
some mod like lootbeams also need another translation key:
'mod_name.rarity_name'

3a) Now in 1.0.6 these rarity is now included and support obscure_tooltips mod:

- raritymod.common
- raritymod.uncommon
- raritymod.rare
- raritymod.epic
- raritymod.unique
- raritymod.legendary
- raritymod.mythic
- raritymod.god

3b) Color Respectively:

- White
- Green
- Blue
- Purple
- Orange
- Gold (Yellow)
- Red
- Red (But if obscure_tooltips is used, more effects is displayed).