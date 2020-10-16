If you have trouble using this translation project, here is a tutorial how to do so.

# Downloading
I recommend you to use TortoiseGit to download this project:
* [TortoiseGit](https://tortoisegit.org/download/)
* [Git for Windows](https://git-scm.com/download/win)

Optional is that you download the repository, in a Zip format, but then you have to download the whole project again when I make updates, not just the updated files.

# Translation Folder
The main folder you are have to use is the [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal).

But you also have to choose between the texture folder you want to use by adding it yourself.
Either [Basic Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Basic%20Texture%20Folder/texture), which reduces the amount of unneeded files, or the [Detailed Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Detailed%20Texture%20Folder/texture), which has more files just to be safe. I currently use the Basic Texture Folder and I don't have any issues so far.

# Usage of the Renewal folder
* Move the System Folder in your root folder (where your exe is)
### GRF Version
* Pack the data folder in a grf and add your custom grf in DATA.ini as first entry via this line-up:  
0=server.grf  
1=rdata.grf  
2=data.grf

# Usage of the Pre-Renewal folder
* Replace the content of the Renewal folder with the content of [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Pre-Renewal).

### Data Folder Version:
* Move the data folder in the root folder
* Be sure that your client is patched with "Read Data Folder First" (it's not recommended by default)

# Usage with your Client Version
As this project supports older and newer Client Versions, there are a few changes to be made depending on your client version.
You also need to replace files in the data folder with the files from [Client Support](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/).
## Clients up to 2018-01-24
You are good to go, no changes required.
## 2018-01-24 or newer
* `System/itemInfo_true_V3.lua`- Either rename it or use it as it is.
## 2018-06-20 or newer
* `System/itemInfo_true_V5.lua` - Either rename it or use it as it is.
### Renewal:
* Use the content of [Data 20180620](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%20180620/)
### Pre-Renewal:
* Use the content of [Data 20180620](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%20180620/)

## 2020 Clients
### Renewal:
* Use the content of [Data 2020](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%202020)
### Pre-Renewal:
* Use the content of [Data 2020](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%202020)
## 2020-08 or newer
### Renewal:
* Use the content of [Data 202008](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/data%20202008/)
### Pre-Renewal:
* Use the content of [Data 202008](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/data%20202008/)
# Nemo Patches
Here I will explain what NEMO profiles you need to use to make this project work properly, but first the link to the profiles:

[NEMO Profiles](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/NEMO%20Profiles)

Note - ItemInfo: I pre-defined the required itemInfo you need for the respective Client, but still can be changed if you want to like stated above.

There you can see many profiles which you need with the *_inputs.db file:
* Profiles like `20180620` are used for that client date respectively or anything near it.
* Profiles like `2019-06` are used for 201906 and higher.
* Profiles like `2019` are used for any client in 2019 until you reach a certain date, like the one above.

Example - Client 2018-06-20 until the next profile:
* 1.) "Select Recommended" before applying any profile for safety.
* 2.) "Load Profile" and select `20180620_Translation.log` (The required .lub path changes pre-done and you only need to press "OK" to confirm it.
* 3.) Now you can select your custom changes you want, like "Custom Windows Title" and so on as you want.
* 4.) Apply your patches and test your client.

Note2 - Quest List: RecommendedQuestInfoList_True_EN contains the latest kRO content which are mostly not implemented yet by rAthena. So can stick to the RecommendedQuestInfoList_EN if you want as well.