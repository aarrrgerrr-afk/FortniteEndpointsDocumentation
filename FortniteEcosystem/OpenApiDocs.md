## Fortnite Ecosystem - OpenAPI Docs

URL: https://api.fortnite.com/ecosystem/v1/docs/openapi.yaml <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```yaml
info:
  title: Fortnite Data API
  version: 1.1.0
  description: |
    <b>A public API to retrieve a list of Fortnite islands and their corresponding engagement metrics.</b>
    <br>
    <br>
    <br>
    Usage Notes / Limitations:
    * Historical data is limited to 7 days
    * Only data for public and discoverable Fortnite islands are available.
    * Islands need at least 5 unique players for the specified time interval for data to appear—otherwise, you'll get a null value.
    * Favorites and recommendations are not supported for some Epic-made games, so these fields will return 0.

openapi: 3.1.1
servers:
  - url: https://api.fortnite.com/ecosystem/v1
  - url: /ecosystem/v1
tags:
  - name: Islands
  - name: Ecosystem
  - name: Genres
```

*Notes*

Serves the raw OpenAPI 3.1.1 specification (`text/yaml`, 42480 bytes) for the Fortnite Data API at version 1.1.0, covering all 18 operations documented in this package. The spec declares two servers, `https://api.fortnite.com/ecosystem/v1` and the relative `/ecosystem/v1`, and its description documents the API-wide limits: historical data limited to 7 days, public and discoverable islands only, at least 5 unique players per interval for metric values to appear (otherwise `null`), and favorites/recommendations returning `0` for some Epic-made games.
Verified working on 2026-12-10 (anonymous request, no auth header).

---

## Fortnite Ecosystem - Docs Redirect

URL: https://api.fortnite.com/ecosystem/v1/docs <br/>
Method: GET <br/>
Auth Required: No

---

*Example Response (shortened)*

```http
HTTP/1.1 302 Found
```

*Notes*

Requests to `/docs` return a `302` redirect to `/docs/` (the rendered documentation at the trailing-slash path) rather than a response body. Use `/docs/openapi.yaml` if you need the raw specification instead of the rendered docs. This endpoint takes no query parameters.
Verified working on 2026-12-10 (anonymous request, no auth header).
