## Epic Status - Statuspage Incidents

URL: https://status.epicgames.com/api/v2/incidents.json <br/>
Method: GET <br/>
Auth Required: No

## Query Parameters

`page`: Pagination page number — verified ignored on this route (see Notes).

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
  ]
}
```

*Notes*

Returns incidents for the Epic Games Public status page (`ft308v428dv3`), newest first, with 50 incidents returned at capture time and only the first shown above. Pagination via `?page=` is ignored on this route: `?page=2` returned a byte-identical response to page 1 (same 50 incidents, from `9ykxr2j1dtzs` to `1jxzlj33x7pg`), so there is no distinct second page to fetch.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Unresolved Incidents

URL: https://status.epicgames.com/api/v2/incidents/unresolved.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "incidents": []
}
```

*Notes*

Returns only incidents that are not yet resolved, in the same shape as `/incidents.json`. The `incidents` array was empty at verification time, consistent with the overall `none` indicator from `/status.json`.
Verified working on 2026-12-10 (anonymous request, no auth header).

## Epic Status - Statuspage Incident

URL: https://status.epicgames.com/api/v2/incidents/{incident_id}.json <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "incident": {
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
    "page_id": "ft308v428dv3",
    "incident_updates": [
      {
        "id": "cdnp5r15yphs",
        "status": "resolved"
      }
    ]
  }
}
```

*Notes*

Detail routes require the `.json` suffix — the bare `/incidents/{incident_id}` route returns 400 "JSON is the only supported type. Check to make sure your request has .json as the end, and that the Content-Type header is set to application/json." The response carries a single object under `incident`, in the same shape as the list entries plus its `incident_updates`, with the repeated `page` object omitted above.
Verified working on 2026-12-10 (anonymous request, no auth header).
