Here I will explain what the [Addons](https://github.com/llchrisll/ROenglishRE/tree/master/Addons) folder contains and how it works:
In most cases the original files only have to be overwritten, if not explained otherwise.

## [jRO Enchants Display](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/jRO%20Enchants%20Display)
kRO doesn't have these Enchantment Prefixes like jRO has, so I made it optionally via seperate folder.

In case you don't know what I mean with `Enchantment Prefixes`:
- Enchantments are like Cards, but for kRO they don't have any entries in these files, so they won't be recognized as such.
- jRO on the other hand, added Prefixes for them to show like `<Fighting Spirit7>` for ID 4822 in the Equipment Name, just like Cards.

## [Custom Lua Support](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Custom%20Lua%20Support)
As of the date of writting, this "feature" doesn't work anymore and needs fixing from WARP's side.
Not sure why it happens, but he updated the patch and function for it, which broke it somehow.

As soon as it works again, I will delete the upper text.

**Important Note:**
Be aware that mose of these files are only tested for lua errors and functionality regarding the original files.
In case you encounter errors, please use the discord for reporting it and PM me with your custom stuff so I can test them efficiently since I'm too lazy to search for stuff like that.
<br/><br/>**_Before using any of these files be sure to make a backup of your original clients. You have been warned!_**

Installation:
Currently I only can provide support via WARP, maybe in the future I will be able to add it for NEMO as well.
Also the patch implemented by _Neo_ currently errors, which I can't fix obviously. So until that is done please use the "custom" patch below.

Here is what you need to do for this to work for WARP:
1. Open Patches/Special.yml in the WARP folder:
  ```
#Add after the
  - AddLuaOverrides:
            title : Add Chris' lua overrides [Experimental]
            recommend : no
            author : llchrisll , Neo-Mind
            desc : Adds the <a href="https://github.com/llchrisll/ROenglishRE/tree/master/Custom%20Lua%20Files">lua files provided by llchrisll</a> to override the existing lua tables and functions. Please check the link for more details.
#this
  - AddCustomLua:
            title : Enable Custom Lua Support
            recommend : no
            author : llchrisll , Neo-Mind
            desc : Enables the use of <a href="https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Custom%20Lua%20Support">llchrisll's Custom Lua Support</a> via seperated files for Custom Items/NPCs, etc. Please check his wiki for more details.
```
2. Copy & Paste the `Custom Lua Files/WARP/Scripts/Patches/CustomLuaSupport.qjs` and add it in your `WARP/Scripts/Patches/` folder
3. Copy & Paste the `Custom Lua Files/Client/data` and `Custom Lua Files/Client/System` folders in your own folder and insert the custom entries/values from the current files into the new ones in `data/luafiles514/lua files/cls` folder, the same way as you did before.<br /> The Custom Quest Files (`System/OngoingQuests_CLS.lub` and `System/RecommendedQuests_CLS.lub`can't be placed in the GRF again, so they need be put in `System` folder again.
4. Afterwards you add the `data/luafiles514/lua files/cls` folder in your GRF and your are done.
5. Test it and report any issues you might experience.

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

### Files which I can't currently test:
* HatEffectInfo
* LapineBoxes

## [Navigation Legacy](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Navigation%20Legacy)
As of commit [Navigation Update](https://github.com/llchrisll/ROenglishRE/commit/4b8cc693b6491bc9edea70b7622364ba0750acf0) I moved the previous Navigation files into `Addons/Navigation Legacy`.
Because this commit removes them of the Renewal folder and introduces an modified `navi_f_krpri.lub` and `navi_f_krsak.lub` in combination of an extra file: `System/Navi_Data_EN.lub`
This file contains the korean text and the translated counterpart for it.

The result of the whole process is that I can skip then tiring process of syncing the ID's kRO uses for their navigation, which mostly changes with each update they do regarding it and only focus on translating the words.
But that also means that the client also reads the kRO files instead, which might not match the emulator content.

For this reason I moved the previous navigation files into `Addons/Navigation Legacy` folder.
Just place those files in the `data/luafiles514/lua files/navigation/` folder again and you have the previous setup. But still use the new Navi_Data_EN.lub as well.

### Custom Navigation Support
I also added support for Custom Navigation Files via the `Custom Lua Support`, except the `navi_picknpc` file, which errors in WARP when I tried adding it and I'm not sure why.