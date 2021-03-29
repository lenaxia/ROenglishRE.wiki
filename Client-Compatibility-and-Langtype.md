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
What does a langtype do anyway?
 1. It defines the service folder (luafiles514/lua files/service_*)
 2. Font the client uses
 3. Login packets, most are supported by rAthena.

Note: These are the only things I'm aware of, if there is more, please tell me. Thanks.

### Langtype List
| langtype | language | Issues | 
| --- | --- | --- |
| 0   | korea |
| 1   | america |
| 2   | japan |
| 3   | china |
| 4   | taiwan |
| 5   | thai |
| 6   | indonesia |
| 7   | philippine | uses different login packets then rAthena handles, requires https://github.com/OpenKore/openkore |
| 12  | brazil |
| 14  | russia | I experienced that clients up to 2018-06-20 and starting with 2020-08-19 are working |
| 15  | vietnam |
| 18  | france |

Note: A detailed list of the langtypes and other important values in s/clientinfo.xml, can be found [here](https://github.com/rathena/rathena/wiki/Clientinfo.xml)