## Epic Status - Statuspage Components

URL: https://status.epicgames.com/api/v2/components.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "page": {
    "id": "ft308v428dv3",
    "name": "Epic Games Public",
    "url": "https://status.epicgames.com",
    "time_zone": "Etc/UTC",
    "updated_at": "2026-12-10T20:14:21.969Z"
  },
  "components": [
    {
      "id": "wf1ys2kx4pxc",
      "name": "Fortnite",
      "status": "operational",
      "created_at": "2018-02-13T03:51:51.718Z",
      "updated_at": "2019-11-15T19:06:39.863Z",
      "position": 1,
      "description": null,
      "showcase": false,
      "start_date": null,
      "group_id": null,
      "page_id": "ft308v428dv3",
      "group": true,
      "only_show_if_degraded": false,
      "components": [
        "l483xcldq6qk",
        "t9xpn32q9jlb",
        "gp7pb08zbsm1",
        "h591868l4p8r",
        "12xt5b2ysxtk",
        "n62jd9mnxgnf",
        "x6np52ybtwrv",
        "689s95gldrs3",
        "vyf8y8054472"
      ]
    }
  ]
}
```

*Notes*

Returns all 92 components on the Epic Games Public status page (`ft308v428dv3`), with only the first entry shown above. Thirteen of the components have `"group": true`, including Fortnite (`wf1ys2kx4pxc`), and group objects carry a nested `components` array of child component IDs. Regular components have `"group": false` and carry a `group_id` pointing at their parent group.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Component

URL: https://status.epicgames.com/api/v2/components/{component_id}.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "component": {
    "id": "l483xcldq6qk",
    "name": "Website",
    "status": "operational",
    "created_at": "2018-02-13T03:51:51.733Z",
    "updated_at": "2025-10-21T15:08:36.747Z",
    "position": 1,
    "description": null,
    "showcase": false,
    "start_date": null,
    "group_id": "wf1ys2kx4pxc",
    "page_id": "ft308v428dv3",
    "group": false,
    "only_show_if_degraded": false
  }
}
```

Group component example (`wf1ys2kx4pxc`, "Fortnite"):

```json
{
  "component": {
    "id": "wf1ys2kx4pxc",
    "name": "Fortnite",
    "status": "operational",
    "created_at": "2018-02-13T03:51:51.718Z",
    "updated_at": "2019-11-15T19:06:39.863Z",
    "position": 1,
    "description": null,
    "showcase": false,
    "start_date": null,
    "group_id": null,
    "page_id": "ft308v428dv3",
    "group": true,
    "only_show_if_degraded": false,
    "components": [
      "l483xcldq6qk",
      "t9xpn32q9jlb",
      "gp7pb08zbsm1",
      "h591868l4p8r",
      "12xt5b2ysxtk",
      "n62jd9mnxgnf",
      "x6np52ybtwrv",
      "689s95gldrs3",
      "vyf8y8054472"
    ]
  }
}
```

*Notes*

Detail routes require the `.json` suffix — the bare `/components/{component_id}` route returns 400 "JSON is the only supported type. Check to make sure your request has .json as the end, and that the Content-Type header is set to application/json." The response carries a single object under `component`, with the repeated `page` object omitted above. Non-group components such as Website (`l483xcldq6qk`) set `group_id` to their parent group, while group components such as Fortnite (`wf1ys2kx4pxc`) instead carry the nested `components` array of child IDs.
Verified working on 2026-12-10 (anonymous request, no auth header).
