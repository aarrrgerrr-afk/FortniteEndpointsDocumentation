## Fortnite Ecosystem - Island Metrics

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "averageMinutesPerPlayer": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "peakCCU": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "favorites": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "minutesPlayed": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "recommendations": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "plays": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "uniquePlayers": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "retention": [{ "d1": null, "d7": null, "timestamp": "2026-12-09T00:00:00.000Z" }]
}
```

*Notes*

Retrieves usage metrics for an island with a bucket interval size of days, keyed by metric name (`averageMinutesPerPlayer`, `peakCCU`, `favorites`, `minutesPlayed`, `recommendations`, `plays`, `uniquePlayers`, `retention`). Each metric is a list of `{value, timestamp}` buckets, except `retention`, which uses `{d1, d7, timestamp}` entries instead. Values are `null` when the island had fewer than 5 unique players for the interval, and historical data is limited to 7 days.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Metrics by Interval

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval} <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`metrics`: Metrics to include in the response (may be specified multiple times): `averageMinutesPerPlayer`, `peakCCU`, `favorites`, `minutesPlayed`, `recommendations`, `plays`, `uniquePlayers`, `retention`
`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "averageMinutesPerPlayer": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "peakCCU": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "favorites": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "minutesPlayed": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "recommendations": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "plays": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "uniquePlayers": [{ "value": null, "timestamp": "2026-12-09T00:00:00.000Z" }],
  "retention": [{ "d1": null, "d7": null, "timestamp": "2026-12-09T00:00:00.000Z" }]
}
```

*Notes*

Retrieves usage metrics for an island with buckets at the specified interval, optionally filtered with repeated `metrics` parameters. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. In this combined response `retention` is excluded from hour and minute intervals and `averageMinutesPerPlayer` is excluded from minute intervals, and values are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Average Minutes Per Player

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/average-minutes-per-player <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Average amount of time in minutes that players spent playing the island, per player, as an `intervals` list of `{value, timestamp}` entries. This metric is only available for `day` intervals — requests with an `hour` or `minute` interval return `404` — and the only valid `interval` values are `day`, `hour`, `minute` (`daily`/`weekly`/`monthly` return `400` `invalid_enum_value`). Values are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Favorites

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/favorites <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Number of times the island was added to a player's favorites during the interval, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval, and favorites return `0` for some Epic-made games where they are not supported.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Minutes Played

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/minutes-played <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Total amount of time in minutes that players spent playing the island during the interval, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Peak CCU

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/peak-ccu <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Peak number of concurrent players playing the island during the interval, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Plays

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/plays <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Number of times players started to play the island in the period — if a player starts a session multiple times, each play is counted — as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval, and an unknown island code returns `404`.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Recommendations

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/recommendations <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Number of times the island was recommended by a player during the interval, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval, and recommendations return `0` for some Epic-made games where they are not supported.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Retention

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/retention <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "d1": null, "d7": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "d1": null, "d7": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Number of users the island retained over the last 1 day (`d1`) and 7 days (`d7`) — unlike the other metric leafs this uses `{d1, d7, timestamp}` entries instead of `{value, timestamp}`. Retention is only available for `day` intervals (an `hour` or `minute` interval returns `404`), and the only valid `interval` values overall are `day`, `hour`, `minute` (`daily`/`weekly`/`monthly` return `400` `invalid_enum_value`). Fields are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Island Unique Players

URL: https://api.fortnite.com/ecosystem/v1/islands/{code}/metrics/{interval}/unique-players <br/>
Method: GET <br/>
Auth Required: No

## Path Parameters

`code`: A valid island code, e.g. `7320-3917-6893`
`interval`: Size of the interval buckets returned — one of `day`, `hour`, `minute`

## Query Parameters

`from`: Start of the date range (inclusive), as a date-time, e.g. `2025-04-29T00:00:00.000Z`
`to`: End of the date range (exclusive), as a date-time, e.g. `2025-04-30T00:00:00.000Z`

---

*Example Response (shortened)*

```json
{
  "intervals": [
    { "value": null, "timestamp": "2026-12-09T00:00:00.000Z" },
    { "value": null, "timestamp": "2026-12-10T00:00:00.000Z" }
  ]
}
```

*Notes*

Number of unique players playing the island in the period, as an `intervals` list of `{value, timestamp}` entries. The only valid `interval` values are `day`, `hour`, and `minute` — `daily`, `weekly`, and `monthly` return `400` with `invalid_enum_value`. Values are `null` when the island had fewer than 5 unique players for the interval.
Verified working on 2026-12-10 (anonymous request, no auth header).
