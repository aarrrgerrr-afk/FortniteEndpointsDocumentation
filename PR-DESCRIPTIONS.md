# PR descriptions — Packages A / E / F / G

Ready-to-paste blocks, one per package. Drafts live in `PR-Drafts/` (`Package-A-FortniteEcosystem/`, `Package-E-EpicStatus/`, `Package-F-StoreGraphQL/`, `Package-G-FNVersion/`); suggested target paths below assume the drafts are copied into the target repo unchanged.

---

## Package A — Fortnite Ecosystem

**Suggested PR title:** Add Fortnite Ecosystem (api.fortnite.com) endpoint documentation

**What does this PR add?**

This PR documents the public Fortnite Ecosystem Data API (`https://api.fortnite.com/ecosystem/v1`), discovered via its own live OpenAPI spec (`GET /ecosystem/v1/docs/openapi.yaml`, spec v1.1.0). It covers all 18 operations in the spec — islands list/detail/rankings, per-island and per-interval metrics (including the 8 individual metric leafs: average-minutes-per-player, favorites, minutes-played, peak-ccu, plays, recommendations, retention, unique-players), genres and genre rankings, and the ecosystem-wide metric aggregates — plus the two companion docs routes (`/docs/openapi.yaml` and the `/docs` redirect). Every operation requires no authentication; example responses are shortened captures from live anonymous requests.

**Files added**

| Target path | Routes covered |
|---|---|
| `FortniteEcosystem/Genres.md` | `GET /ecosystem/v1/genres`; `GET /ecosystem/v1/genres/{slug}/rankings` |
| `FortniteEcosystem/Islands.md` | `GET /ecosystem/v1/islands`; `GET /ecosystem/v1/islands/{code}`; `GET /ecosystem/v1/islands/{code}/rankings` |
| `FortniteEcosystem/IslandMetrics.md` | `GET /ecosystem/v1/islands/{code}/metrics`; `GET /ecosystem/v1/islands/{code}/metrics/{interval}`; `GET …/metrics/{interval}/average-minutes-per-player`; `…/favorites`; `…/minutes-played`; `…/peak-ccu`; `…/plays`; `…/recommendations`; `…/retention`; `…/unique-players` |
| `FortniteEcosystem/GlobalMetrics.md` | `GET /ecosystem/v1/metrics/{interval}`; `GET /ecosystem/v1/metrics/{interval}/in-client-peak-ccu`; `GET /ecosystem/v1/metrics/{interval}/in-match-peak-ccu` |
| `FortniteEcosystem/OpenApiDocs.md` | `GET /ecosystem/v1/docs/openapi.yaml`; `GET /ecosystem/v1/docs` (302 → `/docs/`) |

**Sources**

Live verification 2026-12-10, anonymous (no auth header; DNS-only IP resolution with `curl --resolve`). Operation inventory and interval enum taken from the live OpenAPI spec served at `GET /ecosystem/v1/docs/openapi.yaml` (200, `text/yaml`, 42480 bytes); each operation was then called live with valid parameters and returned 200 with real data.

**Notes for the reviewer**

- **Collision proof (dual method, 2026-12-10):** local repo grep returned 0 hits and GitHub code/issue/PR search returned 0 hits for `ecosystem/v1`, `api.fortnite.com`, `islands/metrics`, and `in-client-peak-ccu`. No existing file documents this API (the unrelated `fortnite.com/api/creative/islands/*` queue endpoints are a different API).
- **Interval correction:** the only valid `interval` values are `day`, `hour`, and `minute`. The previously assumed `daily`/`weekly`/`monthly` each return 400 `invalid_enum_value` (verified live); the drafts document the correct vocabulary throughout.
- The 8 island-metric leafs were each verified individually this session (real island code, `interval=day`, 200 each; an unknown code returns 404). `retention` uses `{d1, d7, timestamp}` entries instead of `{value, timestamp}`; all metric values are `null` below 5 unique players per interval, and historical data is limited to 7 days (per the spec description).
- `GET /docs` returns a 302 redirect to the rendered docs at `/docs/`; use `/docs/openapi.yaml` for the raw spec.

---

## Package E — Epic Status (Statuspage)

**Suggested PR title:** Add Epic Statuspage (status.epicgames.com) endpoint documentation

**What does this PR add?**

This PR documents the Epic Games Public status page JSON API (`https://status.epicgames.com/api/v2`, page `ft308v428dv3`). It covers the 7 known list routes — status, summary, components, incidents (all + unresolved), and scheduled maintenances (all + upcoming) — plus 3 newly verified detail routes (`components/{id}.json`, `incidents/{id}.json`, `scheduled-maintenances/{id}.json`). All routes are unauthenticated GETs; example responses are shortened live captures. The scheduled-maintenances routes are also the source of Fortnite update downtime windows (e.g. "Fortnite: Downtime for v44.00 Update").

**Files added**

| Target path | Routes covered |
|---|---|
| `EpicStatus/Status.md` | `GET /api/v2/status.json`; `GET /api/v2/summary.json` |
| `EpicStatus/Components.md` | `GET /api/v2/components.json`; `GET /api/v2/components/{component_id}.json` (new) |
| `EpicStatus/Incidents.md` | `GET /api/v2/incidents.json`; `GET /api/v2/incidents/unresolved.json`; `GET /api/v2/incidents/{incident_id}.json` (new) |
| `EpicStatus/ScheduledMaintenances.md` | `GET /api/v2/scheduled-maintenances.json`; `GET /api/v2/scheduled-maintenances/upcoming.json`; `GET /api/v2/scheduled-maintenances/{maintenance_id}.json` (new) |

**Sources**

Live verification 2026-12-10, anonymous (no auth header; DNS-only IP resolution with `curl --resolve`). The page returned 92 components (13 groups, including the Fortnite group) and `status.indicator = none` ("All Systems Operational") at capture time; the summary aggregate was 30482 bytes.

**Notes for the reviewer**

- **Collision proof (dual method, 2026-12-10):** local grep returned 0 hits and GitHub search returned 0 hits for `status.epicgames.com`, `scheduled-maintenances`, and `status.json` (broader `statuspage`/`ft308v428dv3`/`incidents/unresolved` also 0 locally). Nothing in the repo currently documents this status page.
- **`.json` suffix required on detail routes:** the bare `/components/{id}`, `/incidents/{id}`, and `/scheduled-maintenances/{id}` routes return 400 ("JSON is the only supported type. Check to make sure your request has .json as the end, and that the Content-Type header is set to application/json."). Only the `.json`-suffixed forms documented here return 200.
- **`?page=` is ignored on `incidents.json`:** `?page=2` returned a byte-identical response to page 1 (same 50 incidents), so there is no reachable second page; the draft documents the parameter as verified-ignored rather than presenting pagination that does not exist.
- Not included: `https://status.epicgames.com/history.atom` exists (200, Atom XML feed) but is not part of the JSON API v2 documented here. Neighbor status hosts (`status.unrealengine.com`, `status.fortnite.com`, `status.epicgames.dev`, `status.fab.com`, `store-status.epicgames.com`) are NXDOMAIN.

---

## Package F — Epic Games Store GraphQL

**Suggested PR title:** Add Epic Games Store GraphQL (store.epicgames.com/graphql) endpoint documentation

**What does this PR add?**

This PR documents three anonymous operations on the Epic Games Store GraphQL endpoint (`POST https://store.epicgames.com/graphql`): the expanded `Catalog.searchStore` catalog query (including `price(country:)`, `promotions`, and `paging`), keyword search via `Catalog.searchStore(keywords:)`, and the storefront module listing via `Storefront.storefrontModules`. These return the same data shapes already documented for the `store-site-backend-static-ipv4.ak.epicgames.com` REST endpoints (`EpicGamesStore/FreePromos.md`, `EpicGamesStore/StorefrontLayout.md`) but through the GraphQL POST endpoint, which was not previously documented. Example responses are shortened live captures.

**Files added**

| Target path | Routes covered |
|---|---|
| `EpicGames/GraphQL/CatalogSearchStore.md` | `POST https://store.epicgames.com/graphql` — `Catalog.searchStore(category:)` expanded with `price`/`promotions`/`paging`; `POST https://store.epicgames.com/graphql` — `Catalog.searchStore(keywords:)` |
| `EpicGames/GraphQL/StorefrontModules.md` | `POST https://store.epicgames.com/graphql` — `Storefront.storefrontModules` (`... on BaseStorefrontModule { title type }`) |

**Sources**

Live verification 2026-12-10, anonymous (no auth header, no login). Note: minimal curl headers (`-A "Mozilla/5.0"` only) received an HTTP 403 Cloudflare challenge; successful requests used browser-like headers — a full Chrome User-Agent plus `Origin`/`Referer` for `https://store.epicgames.com` (with `Accept`/`Accept-Language` and `Sec-Fetch-*` headers) via DNS-only IP resolution (`curl --resolve`). Plain curl reproductions may hit the same Cloudflare challenge.

**Notes for the reviewer**

- **Collision proof (dual method, 2026-12-10):** local grep and GitHub search both returned 0 hits for the exact URL `store.epicgames.com/graphql`. One nuance: the term `searchStore` has a single local hit — an example-response fragment in `EpicGamesStore/FreePromos.md:23`, whose documented URL is the different `store-site-backend-static-ipv4.ak.epicgames.com/freeGamesPromotions` GET endpoint; and `EpicGamesStore/StorefrontLayout.md` documents the same storefront-modules shape via that static host, not via GraphQL. The GraphQL POST operations themselves are undocumented; the drafts cross-reference those REST files. `EpicGames/GraphQL/` currently contains only a one-line `README.md` placeholder, into which these two files would be added.
- **Schema introspection is disabled:** `__schema`/`__type` queries return HTTP 400 ("GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type…"), so fields were confirmed by direct querying and validation-error probing instead. `price` requires a `country` argument (`String!`); `Storefront.BaseStorefrontModule` has **no `id` field** (querying it returns 400).
- **Deliberately not documented as anonymous:** `Product.product` is token-gated ("ProductQuery/product: OrganizationService.getAssociatedOrganizations() requires user to be logged in (token missing)"), and no anonymous `Cart` data fields were found — both are noted in the drafts rather than presented as usable anonymous endpoints.

---

## Package G — FN Version

**Suggested PR title:** Add Fortnite game service /version endpoint documentation

**What does this PR add?**

This PR documents the Fortnite game-service version route (`GET /fortnite/api/version`), which returns live server build info for the current release (app, version/branch, build/cln, server/build dates, module name). It is served identically on two hosts — the primary `mcp-gc.live.fngw.ol.epicgames.com` and the alias `fngw-mcp-gc-livefn.ol.epicgames.com` — and takes no parameters and no authentication. The draft explicitly distinguishes this route from the already-documented VersionCheck endpoint.

**Files added**

| Target path | Routes covered |
|---|---|
| `EpicGames/FN-Service/Game/Version.md` | `GET https://mcp-gc.live.fngw.ol.epicgames.com/fortnite/api/version`; `GET https://fngw-mcp-gc-livefn.ol.epicgames.com/fortnite/api/version` (alias host, identical response) |

**Sources**

Live verification 2026-12-10, anonymous (no auth header); example response is a shortened live capture (`version 44.00`, branch `Release-44.00` at capture time). Host/route collision facts below were independently audited 2026-12-10.

**Notes for the reviewer**

- **Collision proof (dual method, 2026-12-10) — with token-split caveat:** local grep returned **0 hits for the exact string `fortnite/api/version`**, and the exact string is clean on GitHub search as well. The GitHub search *total* for this term is 6, but all 6 are unquoted-query token-split false positives (search tokenizes the slashes): none contains the literal contiguous fragment, and none is open. Every hit was enumerated and inspected — no literal collision.
- **Adjacent coverage is not this route:** `mcp-gc.live` host strings already appear as example values in `EpicGames/FN-Hotconfig/Hotconfig.md` (host in an example config, not a documented route), and the documented `VersionCheck` endpoint (`fortnite/api/v2/versioncheck/:platform` in `EpicGames/FN-Service/Game/VersionCheck.md`) is a different route returning per-platform feature flags; `/fortnite/api/v2/version` returns 404. This PR documents only `/fortnite/api/version` on the two hosts above.
