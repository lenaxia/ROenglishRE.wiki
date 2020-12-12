If you have trouble using this translation project, here is a tutorial how to do so.

# Downloading
I recommend you to use TortoiseGit to download this project:
* [TortoiseGit](https://tortoisegit.org/download/)
* [Git for Windows](https://git-scm.com/download/win)

Optional is that you download the repository, in a Zip format, but then you have to download the whole project again when I make updates, not just the updated files.

# Basic Client Setup
1. kRO Full Client
2. GRF or data folder with translation files  
   (GRF > Requires an entry in DATA.ini file before kRO grfs)
3. Hexed Client picked for the translation files

# Translation Folder
The main folder you are have to use is the [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal).

But you also have to choose between the texture folder you want to use by adding it yourself.
Either [Basic Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Basic%20Texture%20Folder/texture), which reduces the amount of unneeded files, or the [Detailed Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Detailed%20Texture%20Folder/texture), which has more files just to be safe. I currently use the Basic Texture Folder and I don't have any issues so far.

### Pre-Renewal
* Replace the content of the Renewal folder with the content of [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Pre-Renewal).

### Data Folder Version:
* Move the data folder in the root folder
* Be sure that your client is patched with "Read Data Folder First" (it's not recommended by default)

### GRF Version
* Pack the data folder in a grf and add your custom grf in DATA.ini as first entry via this line-up:  
0=server.grf  
1=rdata.grf  
2=data.grf

# Client Date
As this project supports older and newer Client Versions, there are a few changes to be made depending on your client date.
| Client Date | Required ItemInfo | Renewal Data Folder | Pre-Renewal Data Folder |
| --- | --- | --- | --- |
| up to 2018-01-24 | `System/itemInfo.lua` |
| 2018-01-24 or newer | `System/itemInfo_true_V3.lua` |
| 2018-06-20 or newer | `System/itemInfo_true_V5.lua` | [data 20180620](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%2020180620) | [data 20180620](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%2020180620/) |
| 2020 Clients | `System/itemInfo_true_V5.lua` | [data 2020](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%202020) | [data 2020](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%202020) |
| 2020-08 or newer | `System/itemInfo_true_V5.lua` | [data 202008](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%20202008/) | [data 202008](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%20202008/) |
# Nemo Profiles

Note: Requires [NEMO (by 4144)](https://gitlab.com/4144/Nemo/).

Here I will explain what NEMO profiles you need to use to make this project work properly, but first the link to the profiles:   
Note: I pre-defined the required itemInfo you need for the respective Client, but still can be changed if you want to like stated above.
### [NEMO Profiles](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/NEMO%20Profiles)
There you can see many profiles which you need with the *_inputs.db file and here is a explanation how they work:
| Profile | Usage for |
| --- | --- |
| 20180620 | respective client date or anything near it |
| 2019-06 | 201906 and higher |
| 2019 | any client in 2019 until you reach a certain date |

Example - Client 2018-06-20 until the next profile:
* 1.) "Load Profile" and select `20180620_Translation.log` (The required .lub path changes pre-done and you only need to press "OK" to confirm it.
* 2.) "Select Recommended" after applying any profile.
* 3.) Now you can select your custom changes you want, like "Custom Windows Title" and so on as you want.
* 4.) Apply your patches and test your client.

Note2 - Quest List: RecommendedQuestInfoList_True_EN contains the latest kRO content which are mostly not implemented yet by rAthena. So can stick to the RecommendedQuestInfoList_EN if you want as well.