## Epic Status - Statuspage Status

URL: https://status.epicgames.com/api/v2/status.json <br/>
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
  "status": {
    "indicator": "none",
    "description": "All Systems Operational"
  }
}
```

*Notes*

Returns the overall status of the Epic Games Public status page (`ft308v428dv3`). The `status.indicator` field uses the values `none`, `minor`, `major`, and `critical`, of which only `none` was seen during verification, and the human-readable text is carried by the `description` field. This is the lightest-weight endpoint for a simple up/down check.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Summary

URL: https://status.epicgames.com/api/v2/summary.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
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
  ],
  "incidents": [
    {
      "id": "9ykxr2j1dtzs",
      "name": "Sanction appeal portal can return  \"Please enter a valid Reference ID\" for a valid reference id",
      "status": "resolved",
      "created_at": "2026-12-09T20:25:10.472Z",
      "updated_at": "2026-12-10T14:19:34.145Z",
      "monitoring_at": null,
      "resolved_at": "2026-12-10T14:19:34.123Z",
      "impact": "major",
      "shortlink": "https://stspg.io/56fmc609bfdk",
      "started_at": "2026-12-09T20:25:10.461Z",
      "page_id": "ft308v428dv3"
    }
  ],
  "scheduled_maintenances": [
    {
      "id": "c3mr0g1h9m2z",
      "name": "Fortnite: Downtime for v44.00 Update",
      "status": "completed",
      "created_at": "2026-12-05T20:36:11.307Z",
      "updated_at": "2026-12-06T00:55:54.050Z",
      "monitoring_at": null,
      "resolved_at": "2026-12-06T00:55:54.002Z",
      "impact": "maintenance",
      "shortlink": "https://stspg.io/7s6h8910mnxz",
      "started_at": "2026-12-05T20:36:11.273Z",
      "page_id": "ft308v428dv3"
    }
  ],
  "status": {
    "indicator": "none",
    "description": "All Systems Operational"
  }
}
```

*Notes*

Aggregates `components`, `incidents`, `scheduled_maintenances`, and `status` into a single response, replacing separate calls to the individual list routes. The full response was 30,482 bytes at capture time, so only the first entry from each list is shown above and the repeated `page` object is omitted. The `status` object matches the `/status.json` response described above.
Verified working on 2026-12-10 (anonymous request, no auth header).
