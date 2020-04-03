If you have trouble using this translation project, here is a tutorial how to do so.

# Downloading
I recommend you to use TortoiseGit to download this project:
[TortoiseGit](https://tortoisegit.org/download/)
[Git for Windows](https://git-scm.com/download/win)

Optional is that you download the repository, in a Zip format, but then you have to download the whole project, not just the updated files.

# Usage with your Client Version
As this project supports older and newer Client Versions, there are a few changes to be made depending on your client version:
## Clients up to 2018-01-24bRagexeRE
You are good to go, no changes required.
## 2018-01-24bRagexeRE
You need to use the `System/itemInfo_true_v3.lua` and rename it to `itemInfo.lua` or anything else you want, see more at Nemo Patches below.
## 2018-06-20eRagexeRE and newer
Here are two files to use and rename:
#### `System/itemInfo_true_v5.lua`
* Either rename it or use it as it is.
#### `data/luafiles514/lua files/skillinfoz/skilltreeview 20180621.lub`
* Delete or rename the `skilltreeview.lub` and rename the `skilltreeview 20180621.lub` to `skilltreeview.lub`.

# Nemo Patches
In this section I will explain what NEMO patches you need to make this project work properly.
## Item Info Name
Be sure to change this' patches value to this:
![Imgur](https://i.imgur.com/87tQgJ5.png)
or whatever you named your `ItemInfo.lua`

## System Folder - Lub Files
You also need to select these patches and change them according to the type of your Client:
![Imgur](https://i.imgur.com/GN1RTVl.png)
* RE Clients: (Sakray Server)
```
System/CheckAttendance_EN.lub
system\Achievement_list_EN.lub
System/monster_size_effect_sak_new_EN.lub
system\PetEvolutionCln_sak_EN.lub
system\RecommendedQuestInfoList_Sakray_EN
system\OngoingQuestInfoList_Sakray_EN
System\PrivateAirplane_Sak_EN.lub
System/tipbox_EN.lub
System/Towninfo_EN.lub
```
* Non-RE Clients (Main Server):
```
System/CheckAttendance_EN.lub
system\Achievement_list_EN.lub
System/monster_size_effect_new_EN.lub
system\PetEvolutionCln_true_EN.lub
system\RecommendedQuestInfoList_True_EN
system\OngoingQuestInfoList_True_EN
System\PrivateAirplane_true_EN.lub
System/tipbox_EN.lub
System/Towninfo_EN.lub
```