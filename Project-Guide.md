If you have trouble using this translation project, here is a tutorial how to do so.

# Downloading
I recommend you to use TortoiseGit to download this project:
* [TortoiseGit](https://tortoisegit.org/download/)
* [Git for Windows](https://git-scm.com/download/win)

Optional is that you download the repository, in a Zip format, but then you have to download the whole project again when I make updates, not just the updated files.

# Translation Folder
The main folder you are have to use is the [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal).

But you also have to choose between the texture folder you want to use by copying one yourself.
Either [Basic Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Basic%20Texture%20Folder/texture), which has the amount of unneeded files reduced, or the [Detailed Texture Folder](https://github.com/llchrisll/ROenglishRE/tree/master/Detailed%20Texture%20Folder/texture), which has more files just to be safe. I currently use the Basic Texture Folder and I don't have any issues so far.

### Pre-Renewal
To make a Pre-Renewal client, you still need the [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal) folder and then overwrite it with the content of the [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Pre-Renewal) one.

## Data Folder Setup
### Non-GRF Version
* Move the data folder in your Ragnarok root folder (where you're .exe is located)
* Be sure that your client is patched with "Read Data Folder First" (it's not recommended by default)

Note: The client will read everything else missing from the GRF's listed in DATA.ini afterwards!

### GRF Version
* Pack the data folder in a grf and add your custom grf in DATA.ini as first entry.<br /> 
Example:<br />
0=server.grf<br />
1=data.grf<br />
2=rdata.grf<br />

### System Folder
The System folder can't be placed in a GRF, so it goes also in the root folder.

# Client Date
With commit [Version Update](https://github.com/llchrisll/ROenglishRE/commit/0ecc52e0853ffb37c0d0d2f4edbc89c4c838bc16), the default version of this project is 2018-06-20!

As this project supports older and newer Client Versions, there are a few changes to be made depending on your client date.<br />
Just take the main folder from above and copy the contents of one the folders below, over it depending on which client you want to use.
| Client Date | Client Support Folder |
| --- | --- |
| up to 2012-04-10 | [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/2012-04-10/) |
| 2015 |* [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2015)<br />* [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/2015) |
| 2018-01-24 |* [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2018-01-24)<br />* [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/2018-01-24) |
| 2020 Clients |* [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2020)<br />* [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/2020) |
| 2020-08-05 or newer |* [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2020-08-05)<br />* [Pre-Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Pre-Renewal/2020-08-05) |
| 2020-09-02 or newer | * [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2020-09-02) |
| 2021-11-17 or newer | * [Renewal](https://github.com/llchrisll/ROenglishRE/tree/master/Client%20Support/Renewal/2021-11-17) |
# NEMO Profiles and WARP Sessions
Requires [NEMO (by 4144)](https://gitlab.com/4144/Nemo/) and/or [WARP (by Neo-Mind)](https://github.com/Neo-Mind/WARP)

The easiest way to use this project is by taking advantage of the NEMO Profile/WARP Session feature.

#### [NEMO Profiles](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/NEMO%20Profiles) and [WARP Sessions](https://github.com/llchrisll/ROenglishRE/tree/master/Addons/WARP%20Sessions)
| Profile/Session | Usage for |
| --- | --- |
| 2015 | Any client in 2015 until you reach a certain date |
| 2019-06 | 2019-06 and higher |

Each profile/session has the patches with the required values already pre-defined, like itemInfo.lub (itemInfo_EN.lub),
so you only have to press "OK" to confirm the patches.

NEMO Example - Client 2018-06-20 until the next profile:
* 1.) "Load Profile" and select `2018_Translation.log` > Confirm patches
* 2.) "Select Recommended" after applying any profile.
* 3.) Now you can select your custom changes you want, like "Custom Windows Title" and so on.
* 4.) "Apply Selected" and test your client.

WARP Example - Client 2018-06-20 until next profile
* 1.) "Load Session file" and select `2018_Translation.yml` > Confirm patches
* 2.) "Select Recommended" after applying any session.
* 3.) Now you can select your custom changes you want, like "Custom Windows Title" and so on.
* 4.) "Apply Patches" and test your client.

Note - Quest List: RecommendedQuestInfoList_True_EN contains the latest kRO content which are mostly not implemented yet by rAthena. So you can stick to the RecommendedQuestInfoList_EN if you want as well.