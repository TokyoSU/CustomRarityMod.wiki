# 1.20.4: Changed from configs to kubejs
**_Other mods rarity is not supported (like avaritia and the cosmic rarity), you wont be able to use them with this mod !_**

## Startup Scripts

If you need minecraft rarity: "minecraft:common", "minecraft:uncommon", "minecraft:rare" and "minecraft:epic".
```
RarityJSEvents.startupRegister(event =>
{
// Creating new rarity:
    event.addRarity("raritymod.common", "white") // Check the section (1) below.
    event.addRarity("raritymod.uncommon", "green")
});
```

## Client Scripts

```
RarityJSEvents.clientRegister(event =>
{
// Set a rarity to a specific item:
    event.setRarity('minecraft:apple', 'raritymod.uncommon')
    event.setRarity('minecraft:apple', 'minecraft:epic') // <- Using minecraft rarity.

// if you want a whole mod to have this rarity.
   event.setRarityByMod('avaritia', 'minecraft:epic')

// if you want all items a specific rarity (other command like setRarity or setRarityByMod take priority and will be used before this one):
   event.setDefaultRarity('raritymod.uncommon')
});
```

1) Color is hardcoded to the minecraft formatting: [Formatting_codes](https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fminecraft.fandom.com%252fwiki%252fFormatting_codes) be sure to avoid "material_" color, it could crash the game !

2) you can add translation through kubejs or through kubejs/assets, check the mod for more infos.
translation key is like that:
'rarity.mod_name.rarity_name.name'
some mod like lootbeams also need another translation key:
'mod_name.rarity_name'