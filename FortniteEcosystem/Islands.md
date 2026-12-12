## Fortnite Ecosystem - Islands

URL: https://api.fortnite.com/ecosystem/v1/islands <br/>
Method: GET <br/>
Auth Required: No

## Query Parameters

`size`: Maximum number of results to return (1-1000, default 100)
`after`: Cursor; returns results after the specified cursor position
`before`: Cursor; returns results before the specified cursor position

---

*Example Response (shortened)*

```json
{
  "links": {
    "next": "/ecosystem/v1/islands?after=NzMyMC0zOTE3LTY4OTM%3D&size=1",
    "prev": null
  },
  "meta": {
    "count": 1,
    "page": {
      "nextCursor": "NzMyMC0zOTE3LTY4OTM=",
      "prevCursor": null
    }
  },
  "data": [
    {
      "code": "7320-3917-6893",
      "creatorCode": "enzox_off",
      "title": "ENZOX- THE PIT FFA",
      "createdIn": "FNC",
      "tags": ["arena"]
    }
  ]
}
```

*Notes*

Returns a sorted list of islands, sorted by initial release date with newest releases first. Pagination is cursor-based: follow `links.next` / `meta.page.nextCursor` (and `links.prev` / `meta.page.prevCursor` backwards), and `meta.count` is the number of islands in the returned page. Each island carries its `code`, `creatorCode`, `title`, `createdIn` (creation environment, e.g. `FNC` or `UEFN`), and `tags`. Only public and discoverable Fortnite islands are available.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Get Island by Code

URL: https://api.fortnite.com/ecosystem/v1/islands/{code} <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`

---

*Example Response (shortened)*

```json
{
  "code": "7320-3917-6893",
  "creatorCode": "enzox_off",
  "title": "ENZOX- THE PIT FFA",
  "createdIn": "FNC",
  "tags": ["arena", "free for all", "practice"]
}
```

*Notes*

Retrieves metadata for a single island: its `code`, the creator's `creatorCode`, its `title`, where it was created (`createdIn`, e.g. `FNC` or `UEFN`), and its `tags`. Returns `404` if the island code was not found. Only public and discoverable Fortnite islands are available.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Rankings

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/rankings <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`

## Query Parameters

`from`: Start of the hourly range (inclusive) of ranking snapshots to return, as a date-time
`to`: End of the hourly range (exclusive) of ranking snapshots to return, as a date-time

---

*Example Response (shortened)*

```json
{
  "data": []
}
```

*Notes*

Retrieves an island's genre rankings. When both `from` and `to` are omitted, only the latest hourly snapshot (a single record) is returned — supplying `from`/`to` returns an hourly series over the range instead, capped at the 7-day retention window. The example island returned an empty `data` array, i.e. no ranking records. Returns `404` if the island code was not found or is not enabled for data access.
Verified working on 2026-12-10 (anonymous request, no auth header).
