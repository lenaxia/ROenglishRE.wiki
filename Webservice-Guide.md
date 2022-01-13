# Webservice
The year 2020 had a major change regarding Emblems and Hotkeys. You need a extra Web Service, where all those informations are saved to and loaded from.

I use vstumpf's PR [rAthena](https://github.com/rathena/rathena/pull/5731) (SQL) for this, but there is also secretdataz [Athena Web Service](https://github.com/secretdataz/athena-web-service) (PHP) and I will not explain how this is setup, but the client side of it.

For Clients older than 2020-08:
* You need the default [service_korea](https://github.com/llchrisll/ROenglishRE/tree/master/Renewal/data/luafiles514/lua%20files) folder from this project.

For 2020-08 and newer Clients:
* You need to replace some files, see above at [Client Date](https://github.com/llchrisll/ROenglishRE/wiki/Project-Guide#client-date).

## Client Setup
If you need more info about these **service_*** folders, see [Langtype and service_* folders](https://github.com/llchrisll/ROenglishRE/wiki/Langtype-and-lua-files-service_*-folder) for more info.
### For Clients older than 2020-08
1. Open up the `service_*/ExternalSettings_*.lub` and go to lines starting with `Url = { TwitterUrl = "http://0.0.0.0:3000" }`
2. Now change the IP+Port with your server IP and the Port (8888) from the web service, should look like this: `Url = { TwitterUrl = "http://127.0.0.1:8888" }` (Note: I tested it on my local PC)
3. Now repeat the same for every IP:Port below, which should result in this:
```
AccountLinkedUserDataUrl = {
	Save = "http://127.0.0.1:8888/userconfig/save",
	Load = "http://127.0.0.1:8888/userconfig/load"
}
TwitterDataUrl = {
	Auth = "http://127.0.0.1:8888/twitter/user-auth",
	Upload = "http://127.0.0.1:8888/twitter/upload"
}
EmblemDataUrl = {
	Upload = "http://127.0.0.1:8888/emblem/upload",
	Download = "http://127.0.0.1:8888/emblem/download"
}
```
4. Save and close it.
5. Next is to apply the patch `Fix HTTP Emblems in clients` when diffing your client.
4. Test it.

### For Clients 2020-08 and newer
1. Open up the `service_*/ExternalSettings_*.lub` and go to the line with `AssistAddr = "0.0.0.0:3000"`
2. Now change the IP+Port with your server IP and the Port (8888) from the web service, should look like this: `AssistAddr = "127.0.0.1:8888"` (Note: I tested it on my local PC)
3. Save and test it.