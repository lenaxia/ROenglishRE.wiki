Here I will explain what the [Addons](https://github.com/llchrisll/ROenglishRE/tree/master/Addons) folder contains and how it works:
In most cases the original files only have to be overwritten, if not explained otherwise.

## [jRO Enchants Display](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/jRO%20Enchants%20Display)
kRO doesn't have these Enchantment Prefixes like jRO has, so I made it optionally via seperate folder.

In case you don't know what I mean with `Enchantment Prefixes`:
- Enchantments are like Cards, but for kRO they don't have any entries in these files, so they won't be recognized as such.
- jRO on the other hand, added Prefixes for them to show like `<Fighting Spirit7>` for ID 4822 in the Equipment Name, just like Cards.

## [Custom Lua Support](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/Custom%20Lua%20Support)
### Update - 30th September 2022
#### WARP
_Neo_ was able to make the patch work, but he decided to keep it one patch, but changed the config to make use of an .yml file.
That way everybody can decide what they want to load by un/commenting the lines in that.

![image](https://user-images.githubusercontent.com/5730576/193293868-d7aa82f9-8c98-4591-9734-25a418115829.png)You'll see a input, where that file is located and recieve the opportunity to open it in your text editor:

![image](https://user-images.githubusercontent.com/5730576/193293939-e1fcb799-acd5-41f8-a7a1-7d38a3870d44.png)
![image](https://user-images.githubusercontent.com/5730576/193295193-272ccc66-e9dd-4d0f-a935-5e5fc31a1cb7.png)

### Explanation:
The Swap part is to replace the original kRO functions with my customized version located in the cls folder.
As they contain some heavy edits, which also makes overwritting the original functions unneeded.
```## Put all the lua file names to be replaced in this group
Swap:
    DataInfo\accName_F: cls\accname_f
    DataInfo\jobName_F: cls\jobname_f
    DataInfo\QuestInfo_f: cls\questinfo_f
    DataInfo\AddRandomOption_F: cls\addrandomoption_f
    DataInfo\ShadowTable_F: cls\shadowtable_f
    DataInfo\SpriteRobeName_F: cls\spriterobename_f
    transparentItem\transparentItem_f: cls\transparentitem_f
    DataInfo\WeaponTable_F: cls\weapontable_f
    SignBoardList_F: cls\signboardlist_f

## Put all the lua file names to be loaded after the original in this group
LoadAfter:
    # hat effect overrides
    HatEffectInfo\HatEffectInfo: cls\hateffectinfo
    
    # headgear overrides
    DataInfo\accName: cls\accname
    DataInfo\AccessoryId: cls\accessoryid
    DataInfo\TB_Layer_Priority: cls\tb_layer_priority
    
    # lapine overrides
    datainfo\LapineDdukDDakBox: cls\lapineddukddakbox
    datainfo\LapineUpgradeBox: cls\lapineupgradebox
    
    # NPC & Mob overrides
    DataInfo\jobName: cls\jobname
    DataInfo\NPCIdentity: cls\npcidentity
    DataInfo\PetInfo: cls\petinfo
    DataInfo\ShadowTable: cls\shadowtable
    
    # Navigation overrides (Sak & pri suffixes for the keys are automatically added in code)
    Navigation\Navi_Map_kr: cls\navi_map
    Navigation\Navi_Npc_kr: cls\navi_npc
    Navigation\Navi_Mob_kr: cls\navi_mob
    Navigation\Navi_Link_kr: cls\navi_link
    Navigation\Navi_LinkDistance_kr: cls\navi_linkdistance
    Navigation\Navi_NpcDistance_kr: cls\navi_npcdistance
    Navigation\navi_picknpc_kr: cls\navi_picknpc
    Navigation\Navi_Scroll_kr: cls\navi_scroll
    
    # Random option overrides
    DataInfo\EnumVAR: cls\enumvar
    DataInfo\AddRandomOptionNameTable: cls\randomoption
    
    # Robe overrides
    DataInfo\SpriteRobeId: cls\spriterobeid
    DataInfo\SpriteRobeName: cls\spriterobename
    transparentItem\transparentItem: cls\transparentitem
    
    # World view overrides
    worldviewdata\worldviewdata_Language: cls\worldviewdata_language
    worldviewdata\worldviewdata_list: cls\worldviewdata_list
    worldviewdata\worldviewdata_table: cls\worldviewdata_table

    # Other Table overrides 
    SignBoardList: cls\signboardlist
    DataInfo\TitleTable: cls\titletable
    DataInfo\WeaponTable: cls\weapontable```
#### NEMO
4144 still has to code a different logic to make the Custom Navigation and World Map Support work, but everything else works so far.
![image](https://user-images.githubusercontent.com/5730576/193293689-df622232-2b88-4ff5-87b7-db655b90678b.png)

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