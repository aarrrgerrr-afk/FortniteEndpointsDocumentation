## Fortnite Game Service - Version

URL: https://mcp-gc.live.fngw.ol.epicgames.com/fortnite/api/version <br/>
Method: GET <br/>
Auth Required: No

URL: https://fngw-mcp-gc-livefn.ol.epicgames.com/fortnite/api/version <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{"app":"fortnite","serverDate":"2026-12-10T23:34:06.159Z","overridePropertiesVersion":"unknown","cln":"61424985","build":"1067","moduleName":"Fortnite-Core","buildDate":"2026-12-08T00:14:18.170Z","version":"44.00","branch":"Release-44.00","modules":{}}
```

*Notes*

Returns live server build info for the current Fortnite release — app, version/branch, build/cln, serverDate/buildDate, moduleName, and modules. The alias host fngw-mcp-gc-livefn.ol.epicgames.com answers identically, and the mcp-gc host also appears in the FN-Hotconfig/Hotconfig.md example config. Do not confuse this route with the documented VersionCheck endpoint (fortnite/api/v2/versioncheck/:platform in EpicGames/FN-Service/Game/VersionCheck.md), which is a different route returning feature flags per platform, while /fortnite/api/v2/version returns 404. Verified working on 2026-12-10 (anonymous request, no auth header).
