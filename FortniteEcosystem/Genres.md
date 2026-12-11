## Fortnite Ecosystem - Genres

URL: https://api.fortnite.com/ecosystem/v1/genres <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```json
{
  "data": [
    { "slug": "survival", "displayName": "Survival" },
    { "slug": "strategy", "displayName": "Strategy" },
    { "slug": "sports-racing", "displayName": "Sports & Racing" },
    { "slug": "simulation-tycoon", "displayName": "Simulation & Tycoon" },
    { "slug": "shooter", "displayName": "Shooter" }
  ]
}
```

*Notes*

Retrieves the list of genres and their slugs. Each entry pairs a URL-friendly `slug` (e.g. `simulation-tycoon`), used as the `{slug}` path parameter on the genre rankings endpoint, with its human-readable `displayName`. This endpoint takes no query parameters.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Genre Rankings

URL: https://api.fortnite.com/ecosystem/v1/genres/{slug}/rankings <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`slug`: A URL-friendly genre slug from the genres list, e.g. `simulation-tycoon`

## Query Parameters

`at`: Point-in-time snapshot to read, snapped to the hour (date-time); defaults to the latest available snapshot
`after`: Cursor; returns results after the specified cursor position
`before`: Cursor; returns results before the specified cursor position
`size`: Maximum number of results to return (1-1000, default 100)

---

*Example Response (shortened)*

```json
{
  "links": {
    "next": "/ecosystem/v1/genres/simulation-tycoon/rankings?after=MA%3D%3D&size=1&at=2026-12-10T22%3A00%3A00.000Z",
    "prev": null
  },
  "meta": {
    "count": 1,
    "total": 8334,
    "snapshotAvailable": true,
    "snapshot": "2026-12-10T22:00:00.000Z",
    "page": {
      "nextCursor": "MA==",
      "prevCursor": null
    }
  },
  "data": [
    {
      "islandCode": "7875-7934-3852",
      "rank": 1,
      "meta": { "page": { "cursor": "MA==" } }
    }
  ]
}
```

*Notes*

Retrieves the island ranking leaderboard for a genre at a point in time. `at` selects the snapshot (snapped to the hour, defaulting to the latest available) and must not be in the future or more than 7 days old; `meta.snapshotAvailable` and `meta.snapshot` report whether a snapshot exists and its timestamp, and `meta.total` is the full leaderboard size while `meta.count` is the size of the returned page. Pagination is cursor-based via `links` and `meta.page` cursors, and each entry carries the `islandCode`, its `rank`, and its own page `cursor`. Returns `404` if the genre slug was not found.
Verified working on 2026-12-10 (anonymous request, no auth header).
