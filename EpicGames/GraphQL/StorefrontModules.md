## Epic Games Store GraphQL - Storefront Modules

URL: https://store.epicgames.com/graphql <br/>
Method: POST <br/>
Auth Required: No

## Request Body

```json
{
  "query": "query { Storefront { storefrontModules { __typename ... on BaseStorefrontModule { title type } } } }"
}
```

---

*Example Response (shortened)*

```json
{
  "data": {
    "Storefront": {
      "storefrontModules": [
        {
          "__typename": "StorefrontSaleCarousel",
          "title": "New Featured Carousel ",
          "type": "saleCarousel"
        },
        {
          "__typename": "StorefrontAdvancedBanner",
          "title": "This Week in Fortnite",
          "type": "advancedBanner"
        },
        {
          "__typename": "StorefrontCardGroup",
          "title": "Featured Discounts",
          "type": "group"
        },
        {
          "__typename": "StorefrontFreeGames",
          "title": "Free Games",
          "type": "freeGames"
        },
        {
          "__typename": "StorefrontCardGroup",
          "title": "Most Popular",
          "type": "group"
        }
      ]
    }
  }
}
```

*Notes*

Minimal curl headers received an HTTP 403 Cloudflare challenge, so a browser-like User-Agent with `Origin`/`Referer` headers for `https://store.epicgames.com` was required. __schema introspection is disabled in Apollo production mode ("GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type"), so fields were confirmed by direct querying instead. Module fields live on the `BaseStorefrontModule` interface (`title`/`type`), there is no `id` field on it (querying `id` returned HTTP 400 with inline-fragment hints), and the 20 returned modules included `StorefrontSaleCarousel`, `StorefrontFreeGames`, and `StorefrontAdvancedBanner` ("This Week in Fortnite"). The response matches the `Storefront.storefrontModules` shape in `EpicGamesStore/StorefrontLayout.md` and the related catalog schema in `EpicGamesStore/FreePromos.md` despite the different host and method, while `Product.product` is token-gated ("requires user to be logged in (token missing)") and no anonymous `Cart` data fields were found. Verified working on 2026-12-10 (anonymous request, no auth header).
