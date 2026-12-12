## Epic Status - Statuspage Scheduled Maintenances

URL: https://status.epicgames.com/api/v2/scheduled-maintenances.json <br/>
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
  ]
}
```

*Notes*

Returns scheduled maintenances for the Epic Games Public status page (`ft308v428dv3`), with 50 entries returned at capture time and only the first shown above. This route is the source of Fortnite update downtime windows, such as "Fortnite: Downtime for v44.00 Update" (`c3mr0g1h9m2z`) shown above.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Upcoming Scheduled Maintenances

URL: https://status.epicgames.com/api/v2/scheduled-maintenances/upcoming.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "scheduled_maintenances": []
}
```

*Notes*

Returns only scheduled maintenances that are upcoming, in the same shape as `/scheduled-maintenances.json`. The `scheduled_maintenances` array was empty at verification time, meaning no future downtime windows were published on the status page at that moment.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Scheduled Maintenance

URL: https://status.epicgames.com/api/v2/scheduled-maintenances/{maintenance_id}.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "scheduled_maintenance": {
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
    "page_id": "ft308v428dv3",
    "incident_updates": [
      {
        "id": "ggb5f8wz1h5l",
        "status": "completed",
        "body": "The scheduled maintenance has been completed.",
        "incident_id": "c3mr0g1h9m2z"
      }
    ]
  }
}
```

*Notes*

Detail routes require the `.json` suffix — the bare `/scheduled-maintenances/{maintenance_id}` route returns 400 "JSON is the only supported type. Check to make sure your request has .json as the end, and that the Content-Type header is set to application/json." The response carries a single object under `scheduled_maintenance`, in the same shape as the list entries plus its `incident_updates`, with the repeated `page` object omitted above. Entries on this route are the source of Fortnite update downtime windows, such as the v44.00 downtime shown above.
Verified working on 2026-12-10 (anonymous request, no auth header).
