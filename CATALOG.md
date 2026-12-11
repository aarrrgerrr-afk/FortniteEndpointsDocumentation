# Fortnite Endpoints Documentation — Session Catalog

Compiled 2026-12-10 from verified session research only. No new live probing was performed for this catalog.

- Drafts (12 files, `PR-Drafts/`): Package-A-FortniteEcosystem (5), Package-E-EpicStatus (4), Package-F-StoreGraphQL (2), Package-G-FNVersion (1).
- Findings (5 files): `eco-findings.txt`, `status-findings.txt`, `graphql-findings.txt`, `eos-findings.txt`, `collision-audit.txt` (temp `kilo` folder).
- All liveness/collision statements below trace to those files; draft-only details are flagged in §7.

## 1. Summary table — verified 2026-12-10

Collision verdicts use the dual method audited 2026-12-10 (`collision-audit.txt`): local repo grep (`.md`, case-insensitive) **and** GitHub search on `LeleDerGrasshalmi/FortniteEndpointsDocumentation`. "CLEAN" = 0 local hits and 0 GitHub hits for the package terms.

Package A base: `https://api.fortnite.com/ecosystem/v1` · Package E base: `https://status.epicgames.com/api/v2` (page `ft308v428dv3`, Epic Games Public).

| # | Package | Method + path | Status | Collision verdict (grep + GitHub, 2026-12-10) | Draft file |
|---|---------|---------------|--------|------------------------------------------------|------------|
| A1 | A Ecosystem | GET /genres | 200 anon. | CLEAN — grep 0, GitHub 0 | Genres.md |
| A2 | A Ecosystem | GET /genres/{slug}/rankings | 200 anon. | CLEAN — grep 0, GitHub 0 | Genres.md |
| A3 | A Ecosystem | GET /islands | 200 anon. | CLEAN — grep 0, GitHub 0 | Islands.md |
| A4 | A Ecosystem | GET /islands/{code} | 200 anon. | CLEAN — grep 0, GitHub 0 | Islands.md |
| A5 | A Ecosystem | GET /islands/{code}/rankings | 200 anon. | CLEAN — grep 0, GitHub 0 | Islands.md |
| A6 | A Ecosystem | GET /islands/{code}/metrics | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A7 | A Ecosystem | GET /islands/{code}/metrics/{interval} | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A8 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/average-minutes-per-player | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A9 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/favorites | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A10 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/minutes-played | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A11 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/peak-ccu | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A12 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/plays | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A13 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/recommendations | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A14 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/retention | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A15 ★ | A Ecosystem | GET /islands/{code}/metrics/{interval}/unique-players | 200 anon. | CLEAN — grep 0, GitHub 0 | IslandMetrics.md |
| A16 | A Ecosystem | GET /metrics/{interval} | 200 anon. | CLEAN — grep 0, GitHub 0 | GlobalMetrics.md |
| A17 | A Ecosystem | GET /metrics/{interval}/in-client-peak-ccu | 200 anon. | CLEAN — grep 0, GitHub 0 | GlobalMetrics.md |
| A18 | A Ecosystem | GET /metrics/{interval}/in-match-peak-ccu | 200 anon. | CLEAN — grep 0, GitHub 0 | GlobalMetrics.md |
| A19 | A Ecosystem | GET /docs/openapi.yaml | 200 anon., text/yaml, 42480 bytes (spec v1.1.0) | CLEAN (spec source itself; package terms grep 0 / GitHub 0) | OpenApiDocs.md |
| A20 | A Ecosystem | GET /docs | 302 → /docs/ (draft-attested†) | CLEAN (package terms; route not in findings transcript†) | OpenApiDocs.md |
| E1 | E EpicStatus | GET /status.json | 200 anon. | CLEAN — grep 0, GitHub 0 | Status.md |
| E2 | E EpicStatus | GET /summary.json | 200 anon., 30482 bytes | CLEAN — grep 0, GitHub 0 | Status.md |
| E3 | E EpicStatus | GET /components.json | 200 anon. (92 components, 13 groups) | CLEAN — grep 0, GitHub 0 | Components.md |
| E4 | E EpicStatus | GET /components/{id}.json (`.json` required) | 200 anon. — NEW detail route | CLEAN — grep 0, GitHub 0 | Components.md |
| E5 | E EpicStatus | GET /incidents.json | 200 anon. (50 incidents at capture) | CLEAN — grep 0, GitHub 0 | Incidents.md |
| E6 | E EpicStatus | GET /incidents/unresolved.json | 200 anon. (empty at capture) | CLEAN — grep 0, GitHub 0 | Incidents.md |
| E7 | E EpicStatus | GET /incidents/{id}.json (`.json` required) | 200 anon. — NEW detail route | CLEAN — grep 0, GitHub 0 | Incidents.md |
| E8 | E EpicStatus | GET /scheduled-maintenances.json | 200 anon. | CLEAN — grep 0, GitHub 0 | ScheduledMaintenances.md |
| E9 | E EpicStatus | GET /scheduled-maintenances/upcoming.json | 200 anon. (empty at capture) | CLEAN — grep 0, GitHub 0 | ScheduledMaintenances.md |
| E10 | E EpicStatus | GET /scheduled-maintenances/{id}.json (`.json` required) | 200 anon. — NEW detail route | CLEAN — grep 0, GitHub 0 | ScheduledMaintenances.md |
| F1 | F StoreGraphQL | POST https://store.epicgames.com/graphql — `Catalog.searchStore` (category + price/promotions/paging) | 200 anon. (browser-like headers; expanded) | Exact URL CLEAN — grep 0, GitHub 0; term `searchStore` DOCUMENTED example-response only (`EpicGamesStore/FreePromos.md:23`, different host/method) | CatalogSearchStore.md |
| F2 | F StoreGraphQL | POST https://store.epicgames.com/graphql — `Catalog.searchStore(keywords:)` | 200 anon. (keyword search) | Exact URL CLEAN — grep 0, GitHub 0; term `searchStore` DOCUMENTED example-response only (as F1) | CatalogSearchStore.md |
| F3 | F StoreGraphQL | POST https://store.epicgames.com/graphql — `Storefront.storefrontModules` | 200 anon. (20 modules; no `id` field) | Exact URL CLEAN — grep 0, GitHub 0; shape DOCUMENTED via `EpicGamesStore/StorefrontLayout.md` (different host/method) | StorefrontModules.md |
| G1 | G FNVersion | GET https://mcp-gc.live.fngw.ol.epicgames.com/fortnite/api/version | 200 anon. (draft-attested†) | CLEAN exact string — grep 0, GitHub 6 token-split / 0 literal / 0 open; host `mcp-gc.live` DOCUMENTED only as FN-Hotconfig example values | Version.md |
| G2 | G FNVersion | GET https://fngw-mcp-gc-livefn.ol.epicgames.com/fortnite/api/version (alias) | 200 anon., identical answer (draft-attested†) | As G1 (exact string clean; token-split caveat) | Version.md |

★ = one of the 8 island-metric leafs (A8–A15: average-minutes-per-player, favorites, minutes-played, peak-ccu, plays, recommendations, retention, unique-players), each **individually verified this session** at `interval=day` with a real island code (`7320-3917-6893`, 200; dummy code `0000-0000-0000` on `plays` = 404 code-not-found). Findings: `eco-findings.txt:14-21,30-37`. The 18 GET operations A1–A18 are exactly the operations in the live OpenAPI spec (`GET /docs/openapi.yaml`, spec v1.1.0, 18 paths); A19/A20 are the companion docs routes in the same draft file. † = see §7 (Compilation notes) — liveness attested in the draft, not present as a probe transcript in the five findings files.

## 2. New beyond prior knowledge (master prompt §3)

**Count: 7 distinct items** (5 families) — requirement ≥5 satisfied.

1. **Statuspage detail route** `GET /api/v2/components/{id}.json` — 200 (group `wf1ys2kx4pxc` 612 B and non-group `l483xcldq6qk` 472 B on retry); bare route without `.json` = 400.
2. **Statuspage detail route** `GET /api/v2/incidents/{id}.json` — 200 (`9ykxr2j1dtzs`, 2361 B); bare route = 400.
3. **Statuspage detail route** `GET /api/v2/scheduled-maintenances/{id}.json` — 200 (`c3mr0g1h9m2z`, 9043 B); bare route = 400.
4. **`Storefront.storefrontModules`** on POST `https://store.epicgames.com/graphql` — 200, 20 modules (`StorefrontSaleCarousel`, `StorefrontAdvancedBanner` "This Week in Fortnite", `StorefrontFreeGames`, …); fields `title`/`type` via `... on BaseStorefrontModule`, **no `id` field** (400).
5. **Expanded `Catalog.searchStore`** — `namespace`, `productSlug`, `price(country:"US") { totalPrice { originalPrice discountPrice currencyCode } }` (`country` is `String!`, required), `promotions`, `paging { total }` — 200 anonymous (`paging.total = 10617` for category games).
6. **Keyword search** `Catalog.searchStore(keywords:"fortnite")` — 200 anonymous (Fortnite element, `paging.total = 25`).
7. **Interval-vocabulary CORRECTION (Ecosystem)** — the only valid `interval` values are **`day` | `hour` | `minute`**; prior-assumed `daily` / `weekly` / `monthly` each return **400** `invalid_enum_value` ("Invalid enum value. Expected 'day' | 'hour' | 'minute'…"). Spec enum and live 400/200 probes agree (`day` 200, `hour` 200).

Items 1–3 are the NEW detail routes beyond the 7 known Statuspage list routes (E1–E3, E5, E6, E8, E9). Items 4–6 are new against the previously documented REST shapes (`FreePromos.md` / `StorefrontLayout.md` via `store-site-backend-static-ipv4.ak.epicgames.com`). Item 7 corrects Package A prior vocabulary.

## 3. EOS package B/D — deferred (no drafts)

No drafts exist for EOS (Packages B/D). Findings (`eos-findings.txt`, 2026-12-10) show a valid device token was minted (device_auth 200, full token field set) and then presented, yet every candidate stayed gated or dead. **No example success responses exist → nothing documentable yet.**

| Candidate (api.epicgames.dev paths per session brief†) | Result this session | Error |
|---|---|---|
| GET /epic/oauth/v2/tokenInfo ‡ | 401 TOKEN_GATED | `errors.com.epicgames.common.authentication.authentication_failed` |
| GET /epic/oauth/v2/userInfo | 401 TOKEN_GATED | `errors.com.epicgames.unauthorized` |
| GET /epic/id/v2/accounts?accountId=<ACC> (id-v2) | 401 TOKEN_GATED | `errors.com.epicgames.unauthorized` |
| GET /epic/ecom/v3/platforms/EPIC/identities/<ACC>/ownership | 403 TOKEN_GATED | `errors.com.epicgames.forbidden` |
| GET /epic/ecom/v4/identities/<ACC>/entitlements | 403 TOKEN_GATED | `errors.com.epicgames.forbidden` |

- **Token-gated with device token (401/403, audience mismatch).** ‡ `tokenInfo` was probed as `GET /epic/oauth/v2/tokenInfo?token=<redacted>` with the minted device token and still returned 401. The audience-mismatch characterization is from the session brief; the findings file records the statuses/errorCodes above (§7 D6).
- **EOS Connect `external_auth` swap returned 400 this session** — `POST /auth/v1/oauth/token` (external_auth) → 400 `errors.com.epicgames.bad_request` (fields: messageVars, errorMessage, errorCode, correlationId, numericErrorCode, responseStatus, intent, originatingService). The intervening steps did succeed: `GET /account/api/oauth/exchange` 200 (expiresInSeconds, code, creatingClientId) and `POST /account/api/oauth/token` (eg1) 200 with a full token field set. **Discrepancy, noted honestly:** the brief states this swap previously worked on 2026-12-08; the 2026-12-10 findings record only the 400. No corroboration of the earlier success exists in the provided findings files, and no cause can be determined from the evidence — status is therefore OTHER / not documentable now, not "works via external_auth".
- **Avatar / chat / socs / presence on api.epicgames.dev = 404 DEAD (new negatives):** `GET /avatar/v1/public/<ACC>/avatar/fallback` 404, `GET /avatar/v1/<ACC>/avatar/fallback` 404, `GET /chat/v1/public/Fortnite/users/<ACC>/summary` 404, `POST /socs/v1/users/<ACC>/settings/query` 404, `GET /presence/v1/public/<ACC>/presence` 404 (empty error body). These negatives cover the probed `api.epicgames.dev` paths only and do not by themselves kill the EOS services — adjacent open PRs claim that space (§4).
- **Adjacent PR #559 claims the oauth/v2 space:** OPEN PR #559 "Add EOS Auth Service OAuth v2 token documentation" claims only `POST https://api.epicgames.dev/epic/oauth/v2/token` (adds `EpicGames/EOSAuthService/OAuth/Token.md`) — not `tokenInfo`/`userInfo`/`epic/id/v2`. Exact-string checks: `oauth/v2/tokenInfo`, `oauth/v2/userInfo`, `epic/id/v2` grep 0 locally; GitHub search 0 / 0 / 10-token-split-no-literal respectively (`collision-audit.txt` Package B).

## 4. Updated BESSETZT (occupied) list

Surfaces already documented, claimed by open/merged PRs, or present only as example values — do not re-document.

1. **freeGamesPromotions** — documented in `EpicGamesStore/FreePromos.md` (since 2025-06-06 per session brief; PR #334 `allowCountries` pending). Confirmed in collision audit as the single local `searchStore` hit (`FreePromos.md:23`, example-response JSON; doc URL is the `store-site-backend-static-ipv4.ak.epicgames.com/freeGamesPromotions` GET).
2. **api.epicgames.dev/sdk/v1/default** — OPEN PR #544 "Add EOS SDK Config Service default config endpoint".
3. **Lightswitch (both variants)** — documented (session brief).
4. **WaitingRoom** — PR #557 merged (session brief). (Closed PR #563 also bundled Waiting Room updates; see §6.)
5. **Content pages patterns** — documented (session brief).
6. **Storefront v2 catalog/calendar/ssodomains patterns** — documented (session brief).
7. **EGSPlatformService (17 hits)** — documented; collision audit found 17 matches for broader `store.epicgames.com`, all in `EpicGames/EGSPlatformService/` (none `/graphql`).
8. **oauth/v2/token** — OPEN PR #559 adjacent claim (`POST /epic/oauth/v2/token` + `EpicGames/EOSAuthService/` folder; not tokenInfo/userInfo).
9. **epicid/v1 tokenInfo variant** — documented (`EpicGames/AccountService/EpicId/Authentication/TokenInfo.md`, `account-public-service-prod.ol.epicgames.com/account/api/epicid/v1/oauth/tokenInfo`).
10. **mcp-gc.live host strings** — occupied only as FN-Hotconfig example values (`EpicGames/FN-Hotconfig/Hotconfig.md:35,37-47`, 12 lines); hyphenated variant host `fngw-mcp-gc-livefn` appears in 40 files. Host presence ≠ route documentation (see G1/G2).
11. **VersionCheck endpoint** — documented (`EpicGames/FN-Service/Game/VersionCheck.md`, `fortnite/api/v2/versioncheck/:platform` on `fngw-mcp-gc-livefn.ol.epicgames.com`, verified on upstream main) and **distinct from** `/fortnite/api/version` (G1/G2).

## 5. Updated TOT (dead/blocked) list

1. `api.fortnite.com/` root — 404 (session brief).
2. `api.epicgames.dev/` root — 404 (session brief; EOS negatives in §3 are path-level 404s on this host).
3. `/epic/services` — 404 (session brief).
4. `graphql.epicgames.com/graphql` — 404 Gone (session brief; distinct from the live `store.epicgames.com/graphql`).
5. `status.epicgames.com/api/v2/incidents/recent.json` — 404 (session brief).
6. Neighbor status hosts NXDOMAIN — `status.unrealengine.com`, `status.fortnite.com`, `status.epicgames.dev`, `status.fab.com`, `store-status.epicgames.com` (DNS A and CNAME: "DNS name does not exist"; `status-findings.txt`).
7. PRM-Dialogue — 404 (prior session, session brief).
8. Ecosystem intervals `daily` / `weekly` / `monthly` — each 400 `invalid_enum_value` (only `day|hour|minute` valid; `eco-findings.txt`).
9. Store GraphQL `__schema` introspection — disabled (Apollo production: "GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type", HTTP 400; `graphql-findings.txt`).
10. `Product.product` — token-gated (full error: "ProductQuery/product: OrganizationService.getAssociatedOrganizations() requires user to be logged in (token missing)", data null; `graphql-findings.txt`).
11. `Cart` — no anonymous data fields found (guessed `cart`/`getCart`/`items`/`summary` all invalid on `CartQuery`; `__typename`-only is not documentable; `graphql-findings.txt`).
12. Statuspage bare detail routes without `.json` — 400 "JSON is the only supported type…" on all three detail families (`status-findings.txt`).
13. `incidents.json?page=` — ignored (page 2 byte-identical to page 1, same 50 ids `9ykxr2j1dtzs..1jxzlj33x7pg`, size 111027, SHA256 `78F047CDD8490F641C18FD6996F3FC7895CC0BED8AC405A14758F2EB77F0D5C4`; `status-findings.txt`).
14. Neighbors: `status.epicgames.com/history.atom` exists — 200 `application/atom+xml`, 30288 B (noted, **not drafted**: Atom feed, not JSON API v2). `incidents.atom` → 302 to `/history` (no distinct feed).
15. `www.epicgames.com/fortnite/api/blog/getPosts` — 403 bot wall (prior session, session brief).

## 6. Census note (2026-12-10)

Upstream `LeleDerGrasshalmi/FortniteEndpointsDocumentation` (`collision-audit.txt`, GitHub API census fetched 2026-12-10):

- **Open PRs: 21** — lowest #519, highest #562; the set spans the #536–#562 range with gaps (closed/merged numbers absent), plus #519 and #532. Titles include #562 (Magpie Inventory), #561 (social ban), #560 (EOS Connect create user), #559 (EOS Auth OAuth v2 token), #558 (content service), #552 (SOCS), #550 (Presence), #549 (Party v2), #548 (Library v2), #547 (Launcher), #545 (EULA Tracking), #544 (EOS SDK Config default), #542 (Ecommerce ownership token), #541 (Deck feature flag), #540 (Compass), #539 (Chat), #538 (Catalog), #537 (Avatar), #536 (Artifact Delivery), #532 (Clover), #519 (ClaimDailyLoginRewards). Title-keyword flags: ecosystem 0, status 0, GraphQL 0, Magpie 1 (#562), OAuth 1 (#559), version 0 (literal word).
- **Open issues: only #81** ("The Future"). The issues endpoint returned 22 objects = 21 PRs + 1 issue-only. #81's body ("Status of each planned Service:…") makes no status-endpoint claim.
- **PR #563 closed unmerged 2026-12-10** — "Add verified endpoint docs for Waiting Room, Entitlement, Content Service, EOS Auth, Social Ban and Extractable Relics" (the user's earlier bundled PR; not in the open census).

## 7. Compilation notes — discrepancies & provenance (compiler-added)

Required §§1–6 above reproduce the brief; this section records what the compiler found when cross-checking drafts against the five findings files. **No material contradictions** (statuses, totals, ids, and response shapes agree). The following are gaps/abridgements, flagged so nothing is silently upgraded to "findings-verified":

- **D1 — Package G liveness is draft-attested only.** The `/fortnite/api/version` response body in `Version.md` (`version 44.00`, branch `Release-44.00`, `cln 61424985`, `build 1067`, server/build dates) appears in **none** of the five findings files; no GN-version probe transcript was provided. Collision/host facts *are* findings-verified (`collision-audit.txt:54-57,67`). Catalog marks G1/G2 † accordingly.
- **D2 — `/docs` 302 (A20) is draft-only.** `eco-findings.txt:2` corroborates `GET /docs/openapi.yaml` (200, 42480 B, spec 1.1.0) only; the `/docs` → `/docs/` redirect probe is not in the findings transcript.
- **D3 — Ecosystem draft details beyond the findings transcript (no contradiction).** Hour/minute 404s for `average-minutes-per-player` and `retention`, combined-response exclusions, ranking-window rules, and 10-minute bucketing are recorded in the drafts/spec description, but `eco-findings.txt` leaf probes used `interval=day` only (lines 14–24). Also, the draft genre-rankings example uses `size=1`/`after=MA==` (`Genres.md:54`) whereas findings captured `size=100`/`after=OTk=` (`eco-findings.txt:22`) — same endpoint, same `total 8334`/snapshot, different page size.
- **D4 — GraphQL draft abridgements (directionally identical).** Drafts summarize headers as browser-like UA + `Origin`/`Referer`; findings record the full set (Chrome 131 UA + `Accept`/`Accept-Language` + `Origin`/`Referer: …/en-US/browse` + `Sec-Fetch-Site/Mode/Dest`, `graphql-findings.txt:7-12`; minimal `-A "Mozilla/5.0"` headers drew a Cloudflare 403). Drafts shorten the Product error to "requires user to be logged in (token missing)"; findings' full text is quoted in §5 item 10.
- **D5 — Statuspage minor counts.** `ScheduledMaintenances.md` states "50 entries"; `status-findings.txt:28` records bytes (368401) without a count. Transient curl `000` first attempts (components/component detail) are recorded in findings as transport flakiness fixed by retry (`status-findings.txt:98`) and omitted from drafts — harmless.
- **D6 — EOS provenance splits.** `eos-findings.txt` lists relative paths without a host prefix (lines 3–12); the `api.epicgames.dev` host attribution and "audience mismatch" wording, plus the 2026-12-08 `external_auth` prior success, come from the session brief, not the findings file. The 2026-12-10 `external_auth` 400 itself is findings-verified (line 15). Brief-only TOT/BESSETZT items with no findings-file corroboration (§4 items 3–6; §5 items 1–5, 7, 15) are included exactly as briefed and labeled as such.
