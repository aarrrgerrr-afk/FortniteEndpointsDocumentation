## Epic Games Store GraphQL - Catalog Search

URL: https://store.epicgames.com/graphql <br/>
Method: POST <br/>
Auth Required: No

## Request Body

```json
{
  "query": "query { Catalog { searchStore(category:\"games\", count:1) { elements { title id namespace productSlug price(country:\"US\") { totalPrice { originalPrice discountPrice currencyCode } } promotions { promotionalOffers { promotionalOffers { startDate endDate } } } } paging { total } } } }"
}
```

---

*Example Response (shortened)*

```json
{
  "data": {
    "Catalog": {
      "searchStore": {
        "elements": [
          {
            "title": "Underground Waifus TCG",
            "id": "b3c31de27f6943e5a5021cb295355059",
            "namespace": "469efc19125a4c3fb518e4723ad3010e",
            "productSlug": null,
            "price": {
              "totalPrice": {
                "originalPrice": 0,
                "discountPrice": 0,
                "currencyCode": "USD"
              }
            },
            "promotions": null
          }
        ],
        "paging": {
          "total": 10617
        }
      }
    }
  }
}
```

*Notes*

Minimal curl headers received an HTTP 403 Cloudflare challenge, so a browser-like User-Agent with `Origin`/`Referer` headers for `https://store.epicgames.com` was required. __schema introspection is disabled in Apollo production mode ("GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type"), so fields were confirmed by direct querying instead. The `price` field requires a `country` argument (`String!`, here `"US"`), `promotions` can be `null`, and the response schema matches the REST shape documented in `EpicGamesStore/FreePromos.md` (and `EpicGamesStore/StorefrontLayout.md` for the related storefront schema) despite the different host and method. `Product.product` is token-gated ("requires user to be logged in (token missing)") and no anonymous `Cart` data fields were found. Verified working on 2026-12-10 (anonymous request, no auth header).

---

### Search by Keywords

URL: https://store.epicgames.com/graphql <br/>
Method: POST <br/>
Auth Required: No

## Request Body

```json
{
  "query": "query { Catalog { searchStore(keywords:\"fortnite\", count:1) { elements { title id } paging { total } } } }"
}
```

---

*Example Response (shortened)*

```json
{
  "data": {
    "Catalog": {
      "searchStore": {
        "elements": [
          {
            "title": "Fortnite",
            "id": "09176f4ff7564bbbb499bbe20bd6348f"
          }
        ],
        "paging": {
          "total": 25
        }
      }
    }
  }
}
```

*Notes*

Minimal curl headers received an HTTP 403 Cloudflare challenge, so a browser-like User-Agent with `Origin`/`Referer` headers for `https://store.epicgames.com` was required. __schema introspection is disabled in Apollo production mode ("GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type"), so fields were confirmed by direct querying instead. This operation uses the `keywords` argument on `Catalog.searchStore` and returns the same response-schema family as `EpicGamesStore/FreePromos.md` (and `EpicGamesStore/StorefrontLayout.md` for the related storefront schema) despite the different host and method. `Product.product` is token-gated ("requires user to be logged in (token missing)") and no anonymous `Cart` data fields were found. Verified working on 2026-12-10 (anonymous request, no auth header).
