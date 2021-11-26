## Client Compatibilty
This project supports from 2015 till the latest clients (I hope at least).
Currently I tested the following clients with the required adjustments:
(see "Client Support" folder and especially the "Project Guide" page)

Note: I'm not sure if I missed any feature which comes with a certain client,
because at the time I tested it I looked for the Digital Space Robe and High item ID Support.

| Client Date | Features | Issues |
| --- | --- | --- |
| 2015-10-29
| 2018-01-31
| 2018-04-04
| 2018-06-20
| 2018-09-09 | Robes like Digital Space
| 2018-12-05 | High Item ID Support
| 2019-04-18
| 2019-06-05 | new Map Name Display - System/mapInfo_true_EN.lub
| 2019-06-19
| 2019-09-18
| 2020-03-04 | changes Hotkey, Emblem saving method to web service
| 2020-04-01
| 2020-08-19 | 4th Classes, changed Hotkey, Emblem web service handling
| 2020-09-02
| 2021-01-07

## Supported Langtypes
What does a langtype do anyway? (According to my tests)
 1. It defines the service folder (luafiles514/lua files/service_*)
 2. Font the client uses
 3. Login packets, most are supported by rAthena.

### Langtype List
You can also force the client to read only [service_korea](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal/data/luafiles514/lua%20files/service_korea) folder with the patch "Always load Korea ExternalSettings lua file".

In case that patch doesn't work, you need to rename the **service_korea** folder,
depending on the langtype you set in your s/clientinfo.xml, for it work, see below.
As for the file names, just replace the **_kr** and **_kr_sak** with the respective values from **file name ending**.

* _kr = Ragexe.exe Clients
* _kr_sak = RagexeRE.exe Clients

| langtype | language/folder name | file name ending | Issues | 
| --- | --- | --- | --- |
| 0   | korea | _kr<br>_kr_sak | |
| 1   | usa | _usa<br>_usa_sak | |
| 2   | japan | _jp<br>_jp_sak | |
| 3   | china | _ch<br>_ch_sak | |
| 4   | taiwan | _tw<br>_tw_sak | |
| 5   | thailand | _th<br>_th_sak | |
| 6   | indonesia | _id<br>_id_sak | |
| 7   | philippine | _ph<br>_ph_sak | uses different login packets then rAthena handles, requires https://github.com/OpenKore/openkore |
| 12  | brazil | _br<br>_br_sak | |
| 14  | russia/ru | _ru<br>_ru_sak | I experienced that clients up to 2018-06-20 and starting with 2020-08-19 are working |
| 15  | vietnam | _vn<br>_vn_sak | |
| 18  | france | _fr<br>_fr_sak | |

Note: A detailed list of the langtypes and other important values in s/clientinfo.xml, can be found [here](https://github.com/rathena/rathena/wiki/Clientinfo.xml)