Here I will explain what the [Addons](https://github.com/llchrisll/ROenglishRE/tree/master/Addons) folder contains and how it works:
In most cases the original files only have to be overwritten, if not explained otherwise.

## [jRO Enchants Display](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/jRO%20Enchants%20Display)
kRO doesn't have these Enchantment Prefixes like jRO has, so I made it optionally via seperate folder.

In case you don't know what I mean with `Enchantment Prefixes`:
- Enchantments are like Cards, but for kRO they don't have any entries in these files, so they won't be recognized as such.
- jRO on the other hand, added Prefixes for them to show like `<Fighting Spirit7>` for ID 4822 in the Equipment Name, just like Cards.

## [Custom Lua Support](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Custom%20Lua%20Support)
### Update - 15th September 2022
As of the current time, we (_Neo_ and 4144) are on it to fix it for WARP and NEMO, there will be new patches, split by category, like Headgears.
That way you can enable the patch you really need and ignore everything else.

The only patches causing complete issues are the Navigation and World Map:
See below at [Custom Navigation Support](https://github.com/llchrisll/ROenglishRE/wiki/Addons-and-Customization#custom-navigation-support), which maybe also affects the World Map patch.

As soon as it's confirmed working, I will delete the upper text and update this further, like images and stuff.

**Important Note:**
Be aware that mose of these files are only tested for lua errors and functionality regarding the original files.
In case you encounter errors, please use the discord for reporting it and PM me with your custom stuff so I can test them efficiently since I'm too lazy to search for stuff like that.
<br/><br/>**_Before using any of these files be sure to make a backup of your original clients. You have been warned!_**

Installation:
1. Copy & Paste the `Custom Lua Files/Client/data` and `Custom Lua Files/Client/System` folders in your own folder and insert the custom entries/values from the current files into the new ones in `data/luafiles514/lua files/cls` folder, the same way as you did before.<br /> The Custom Quest Files (`System/OngoingQuests_CLS.lub` and `System/RecommendedQuests_CLS.lub`can't be placed in the GRF again, so they need be put in `System` folder again.
2. Afterwards you add the `data/luafiles514/lua files/cls` folder in your GRF and your are done.
3. Test it and report any issues you might experience.

### Tested Files:
* Mob/NPC/Pets
* Headgear
* Quests
* Weapon

### Files which I'm not gonna test:
* DrawItemonAura
* Random Options
* Shadow Table
* TB_Layer_Priority
* Title Table
* HatEffectInfo
* LapineBoxes

## [Navigation Legacy](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Navigation%20Legacy)
As of commit [3rd April 2022](https://github.com/llchrisll/ROenglishRE/commit/4b8cc693b6491bc9edea70b7622364ba0750acf0) I moved the previous Navigation files into `Addons/Navigation Legacy`.
Because this commit removes them of the Renewal folder and introduces an modified `navi_f_krpri.lub` and `navi_f_krsak.lub` in combination of an extra file: `System/Navi_Data_EN.lub`
This file contains the korean text and the translated counterpart for it.

The result of the whole process is that I can skip then tiring process of syncing the ID's kRO uses for their navigation, which mostly changes with each update they do regarding it and only focus on translating the words.
But that also means that the client also reads the kRO files instead, which might not match the emulator content.

For this reason I moved the previous navigation files into `Addons/Navigation Legacy` folder.
Just place those files in the `data/luafiles514/lua files/navigation/` folder again and you have the previous setup. But still use the new Navi_Data_EN.lub as well.

### Custom Navigation Support
I also tried to add support for Custom Navigation Files via the `Custom Lua Support`, but it prints errors when I tried adding it.
According to _Neo_ and 4144, it requires a new type of code as it's different as the other lua files.