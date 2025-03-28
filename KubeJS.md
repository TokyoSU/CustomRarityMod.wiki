# 1.20.1 and 1.20.4: Changed from configs to kubejs
**_Other mods rarity is not supported (like avaritia and the cosmic rarity), you wont be able to use them with this mod !_**

## Client Scripts

If you need minecraft rarity: "minecraft:common", "minecraft:uncommon", "minecraft:rare" and "minecraft:epic".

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
})
```

## Startup Scripts

```
RarityJSEvents.startupRegister(event =>
{
    event.addRarity("raritymod.common", "white")
    event.addRarity("raritymod.uncommon", "green")
});
```

you can create any rarity, color is hardcoded (use the name of the color): [Formatting_codes](https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fminecraft.fandom.com%252fwiki%252fFormatting_codes)
you can add translation through kubejs or through kubejs/assets, check the mod for more infos.

translation key is like that:
'rarity.mod_name.rarity_name.name'
some mod like lootbeams also need another translation key:
'mod_name.rarity_name'