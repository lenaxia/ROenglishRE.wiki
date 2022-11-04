# Webservice
The year 2020 had a major change regarding Emblems and Hotkeys. You need a extra Web Service, where all those informations are saved to and loaded from.

## Client Setup
If you need more info about these **service_*** folders, see [Langtype and service_* folders](https://github.com/llchrisll/ROenglishRE/wiki/Langtype-and-service_*-folder).

1. Open up the `service_*/ExternalSettings_*.lub` and go to the following lines:
```
AssistAddr = "0.0.0.0:3000"
-----------------------------------------
-- Old client compatibility [Secret]
-- (Just change the "AssistAddr" to your IP)
-----------------------------------------
Url = { TwitterUrl = 'http://'..AssistAddr }
AccountLinkedUserDataUrl = {
	Save = 'http://'..AssistAddr..'/userconfig/save',
	Load = 'http://'..AssistAddr..'/userconfig/load'
}
TwitterDataUrl = {
	Auth = 'http://'..AssistAddr..'/twitter/user-auth',
	Upload = 'http://'..AssistAddr..'/twitter/upload'
}
EmblemDataUrl = {
	Upload = 'http://'..AssistAddr..'/emblem/upload',
	Download = 'http://'..AssistAddr..'/emblem/download'
}
```
2. Now edit the IP+Port in `AssistAddr` to your server IP and Port (8888) from the web service.
3. Save and close it.
4. Test it.

### Note
For **Clients older than 2020-08** you also need to apply the patch `Fix HTTP Emblems in clients` when diffing your client.