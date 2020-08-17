```
GET https://www.stackadapt.com/coinmarketcap/quotes
```

Returns the latest market quote for one or more cryptocurrencies. Use the `"convert"` option to return market values in multiple fiat and cryptocurrency conversions in the same call. Quotes are updated once every 60 seconds.

## Parameters

| Name             | Type    | Default                                                                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                               |
|:-----------------|:--------|:-------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **id**           | string  |                                                                                                                          | One or more comma-separated cryptocurrency CoinMarketCap IDs. At least one `"id"` or `"slug"` or `"symbol"` is required for this request.                                                                                                                                                                                                                                                                                                 |
| **slug**         | string  |                                                                                                                          | Alternatively pass a comma-separated list of cryptocurrency slugs. At least one `"id"` or `"slug"` or `"symbol"` is required for this request.                                                                                                                                                                                                                                                                                            |
| **symbol**       | string  |                                                                                                                          | Alternatively pass one or more comma-separated cryptocurrency symbols. At least one `"id"` or `"slug"` or `"symbol"` is required for this request.                                                                                                                                                                                                                                                                                        |
| **convert**      | string  |                                                                                                                          | Optionally calculate market quotes by passing a comma-separated list of cryptocurrency or fiat currency symbols. A list of supported fiat options can be found [here](https://github.com/stackadapt/coinmarketcap/wiki/Fiat-Currencies). Each conversion is returned in its own `"quote"` object.                                                                                                                                         |
| **convert_id**   | string  |                                                                                                                          | Optionally calculate market quotes by CoinMarketCap ID instead of symbol. This option is identical to convert outside of ID format. For example, `convert_id=1,2781` would replace `convert=BTC,USD` in your query. This parameter cannot be used when `convert` is used.                                                                                                                                                                 |
| **aux**          | string  | num_market_pairs, cmc_rank, date_added, tags, platform, max_supply, circulating_supply, total_supply, is_active, is_fiat | Optionally specify a comma-separated list of supplemental data fields to return. The following auxiliary fields are available: `"circulating_supply"`, `"cmc_rank"`, `"date_added"`, `"is_active"`, `"is_fiat"`, `"market_cap_by_total_supply"`, `"max_supply"`, `"num_market_pairs"`, `"platform"`, `"tags"`, `"total_supply"`, `"volume_24h_reported"`, `"volume_30d_reported"`, `"volume_30d"`, `"volume_7d_reported"`, `"volume_7d"`. |
| **skip_invalid** | boolean | false                                                                                                                    | Pass true to relax request validation rules. When requesting records on multiple cryptocurrencies an error is returned if no match is found for one or more requested cryptocurrencies. If set to `true`, invalid lookups will be skipped allowing valid cryptocurrencies to still be returned.                                                                                                                                           |
| **return**       | integer | 200                                                                                                                      | Simulate returning a specific response. Can be one of `200`, `400`, `401`, `403`, `429` or `500`.                                                                                                                                                                                                                                                                                                                                         |

## Responses

```
200 Successful
```

| Name                                                                             | Type                                                                                 | Description                                             |                                                                                                                                                                                      |
|:---------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|:--------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **data**                                                                         | object                                                                               | A map of cryptocurrency objects by ID, symbol, or slug. |                                                                                                                                                                                      |
|                                                                                  | **Name**                                                                             | **Type**                                                | **Description**                                                                                                                                                                      |
|                                                                                  | **id**                                                                               | integer                                                 | The unique CoinMarketCap ID for this cryptocurrency.                                                                                                                                 |
|                                                                                  | **name**                                                                             | string                                                  | The name of this cryptocurrency.                                                                                                                                                     |
|                                                                                  | **symbol**                                                                           | string                                                  | The ticker symbol for this cryptocurrency, always in all caps.                                                                                                                       |
|                                                                                  | **slug**                                                                             | string                                                  | The web URL friendly shorthand version of this cryptocurrency name.                                                                                                                  |
|                                                                                  | **is_active**                                                                        | integer [0,1]                                           | `1` if this cryptocurrency has at least one active market currently being tracked by the platform, otherwise `0`. A value of `1` is analogous with `listing_status=active`.          |
|                                                                                  | **is_fiat**                                                                          | integer [0,1]                                           | `1` if this is a fiat currency.                                                                                                                                                      |
|                                                                                  | **cmc_rank**                                                                         | integer                                                 | The cryptocurrency's CoinMarketCap rank by market cap.                                                                                                                               |
|                                                                                  | **num_market_pairs**                                                                 | integer                                                 | The number of active trading pairs available for this cryptocurrency across supported exchanges.                                                                                     |
|                                                                                  | **circulating_supply**                                                               | number                                                  | The approximate number of coins circulating for this cryptocurrency.                                                                                                                 |
|                                                                                  | **total_supply**                                                                     | number                                                  | The approximate total amount of coins in existence right now (minus any coins that have been verifiably burned).                                                                     |
|                                                                                  | **max_supply**                                                                       | number                                                  | The expected maximum limit of coins ever to be available for this cryptocurrency.                                                                                                    |
|                                                                                  | **date_added**                                                                       | string                                                  | Timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) of when this cryptocurrency was added to CoinMarketCap.                                                               |
|                                                                                  | **tags**                                                                             | array                                                   | Array of tags associated with this cryptocurrency. Currently only a mineable tag will be returned if the cryptocurrency is mineable. Additional tags will be returned in the future. |
|                                                                                  | **[platform](https://github.com/stackadapt/coinmarketcap/wiki/Structures#platform)** | object                                                  | Metadata about the parent cryptocurrency platform this cryptocurrency belongs to if it is a token, otherwise `null`.                                                                 |
|                                                                                  | **last_updated**                                                                     | string                                                  | Timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) of the last time this cryptocurrency's market data was updated.                                                       |
|                                                                                  | **[quote](https://github.com/stackadapt/coinmarketcap/wiki/Structures#quote)**       | object                                                  | A map of market quotes in different currency conversions. The default map included is `USD`.                                                                                         |
|                                                                                  |                                                                                      |                                                         |                                                                                                                                                                                      |
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object                                                                               | Standardized status object for API calls.               |                                                                                                                                                                                      |

---

```
400 Bad Request
```

| Name                                                                             | Type   | Description                               |
|:---------------------------------------------------------------------------------|:-------|:------------------------------------------|
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object | Standardized status object for API calls. |

---

```
401 Unauthorized
```

| Name                                                                             | Type   | Description                               |
|:---------------------------------------------------------------------------------|:-------|:------------------------------------------|
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object | Standardized status object for API calls. |

---

```
403 Forbidden
```

| Name                                                                             | Type   | Description                               |
|:---------------------------------------------------------------------------------|:-------|:------------------------------------------|
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object | Standardized status object for API calls. |

---

```
429 Too Many Requests
```

| Name                                                                             | Type   | Description                               |
|:---------------------------------------------------------------------------------|:-------|:------------------------------------------|
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object | Standardized status object for API calls. |

---

```
500 Internal Server Error
```

| Name                                                                             | Type   | Description                               |
|:---------------------------------------------------------------------------------|:-------|:------------------------------------------|
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object | Standardized status object for API calls. |
