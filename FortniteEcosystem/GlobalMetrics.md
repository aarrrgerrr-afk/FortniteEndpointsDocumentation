## Fortnite Ecosystem - Global Metrics

URL: https://api.fortnite.com/ecosystem/v1/metrics/{interval} <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`metrics`: Metrics to include in the response (may be specified multiple times): `inMatchPeakCCU`, `inClientPeakCCU`
`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "inMatchPeakCCU": [
    { "value": 1752443, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": 1780706, "timestamp": "2026-12-10T00:00:00.000Z" }
  ],
  "inClientPeakCCU": [
    { "value": 2744252, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": 2710295, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Retrieves ecosystem-wide usage metrics with buckets at the specified interval, keyed by metric name (`inMatchPeakCCU`, `inClientPeakCCU`), each a list of `{value, timestamp}` buckets. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. When `interval` is minutes, buckets are returned at every 10 minute interval, and historical data is limited to 7 days.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Global In-Client Peak CCU

URL: https://api.fortnite.com/ecosystem/v1/metrics/{interval}/in-client-peak-ccu <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": 2744252, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": 2710295, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Retrieves the peak number of clients connected across all of Fortnite for each interval bucket, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Historical data is limited to 7 days.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Global In-Match Peak CCU

URL: https://api.fortnite.com/ecosystem/v1/metrics/{interval}/in-match-peak-ccu <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": 1752443, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": 1780706, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Retrieves the peak number of concurrent players actively in a match across all of Fortnite for each interval bucket, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Historical data is limited to 7 days.
Verified working on 2026-12-10 (anonymous request, no auth header).
