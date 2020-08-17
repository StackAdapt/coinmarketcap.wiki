```
GET https://www.stackadapt.com/coinmarketcap/map
```

Returns a mapping of all cryptocurrencies to unique CoinMarketCap ids. Per our best practices we recommend utilizing CMC ID instead of cryptocurrency symbols to securely identify cryptocurrencies with our other endpoints and in your own application logic. Each cryptocurrency returned includes typical identifiers such as `name`, `symbol`, and `token_address` for flexible mapping to `id`.

By default this endpoint returns cryptocurrencies that have actively tracked markets on supported exchanges. You may receive a map of all inactive cryptocurrencies by passing `listing_status=inactive`. You may also receive a map of registered cryptocurrency projects that are listed but do not yet meet methodology requirements to have tracked markets via `listing_status=untracked`.

Cryptocurrencies returned include `first_historical_data` and `last_historical_data` timestamps to conveniently reference historical date ranges available to query with historical time-series data endpoints. You may also use the `aux` parameter to only include properties you require to slim down the payload if calling this endpoint frequently.

## Parameters

| Name               | Type             | Default                                                          | Description                                                                                                                                                                                                                                                                                                                                |
|:-------------------|:-----------------|:-----------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **listing_status** | string           | active                                                           | Only active cryptocurrencies are returned by default. Pass `"inactive"` to get a list of cryptocurrencies that are no longer active. Pass `"untracked"` to get a list of cryptocurrencies that are listed but do not yet meet methodology requirements to have tracked markets available. You may pass one or more comma-separated values. |
| **start**          | integer >= 1     | 1                                                                | Optionally offset the start (1 - based index) of the paginated list of items to return.                                                                                                                                                                                                                                                    |
| **limit**          | integer [1,5000] | 1000                                                             | Optionally specify the number of results to return. Use this parameter and the `start` parameter to determine your own pagination size.                                                                                                                                                                                                    |
| **sort**           | string           | id                                                               | What field to sort the list of cryptocurrencies by. Can be either `"id"` or `"cmc_rank"`.                                                                                                                                                                                                                                                  |
| **symbol**         | string           |                                                                  | Optionally pass a comma-separated list of cryptocurrency symbols to return CoinMarketCap IDs for. If this option is passed, other options will be ignored.                                                                                                                                                                                 |
| **aux**            | string           | platform, first_historical_data, last_historical_data, is_active | Optionally specify a comma-separated list of supplemental data fields to return. The following auxiliary fields are available: `"first_historical_data"`, `"is_active"`, `"last_historical_data"`, `"platform"`, `"status"`.                                                                                                               |
| **return**         | integer          | 200                                                              | Simulate returning a specific response. Can be one of `200`, `400`, `401`, `403`, `429` or `500`.                                                                                                                                                                                                                                          |

## Responses

```
200 Successful
```

| Name                                                                             | Type                                                                                 | Description                               |                                                                                                                                                                                  |
|:---------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|:------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **data**                                                                         | array                                                                                | Array of cryptocurrency object results.   |                                                                                                                                                                                  |
|                                                                                  | **Name**                                                                             | **Type**                                  | **Description**                                                                                                                                                                  |
|                                                                                  | **id**                                                                               | integer                                   | The unique CoinMarketCap ID for this cryptocurrency.                                                                                                                             |
|                                                                                  | **name**                                                                             | string                                    | The name of this cryptocurrency.                                                                                                                                                 |
|                                                                                  | **symbol**                                                                           | string                                    | The ticker symbol for this cryptocurrency, always in all caps.                                                                                                                   |
|                                                                                  | **slug**                                                                             | string                                    | The web URL friendly shorthand version of this cryptocurrency name.                                                                                                              |
|                                                                                  | **is_active**                                                                        | integer [0,1]                             | `1` if this cryptocurrency has at least one active market currently being tracked by the platform, otherwise `0`. A value of `1` is analogous with `listing_status=active`.      |
|                                                                                  | **rank**                                                                             | integer                                   | The cryptocurrency's CoinMarketCap rank by market cap. This field is only returned if sorting by `"cmc_rank"`.                                                                   |
|                                                                                  | **status**                                                                           | string                                    | The listing status of the cryptocurrency. This field is only returned if requested through the `aux` request parameter. Can be either `"active"`, `"inactive"` or `"untracked"`. |
|                                                                                  | **first_historical_data**                                                            | string                                    | Timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) of the date this cryptocurrency was first available on the platform.                                              |
|                                                                                  | **last_historical_data**                                                             | string                                    | Timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) of the last time this cryptocurrency's market data was updated.                                                   |
|                                                                                  | **[platform](https://github.com/stackadapt/coinmarketcap/wiki/Structures#platform)** | object                                    | Metadata about the parent cryptocurrency platform this cryptocurrency belongs to if it is a token, otherwise `null`.                                                             |
|                                                                                  |                                                                                      |                                           |                                                                                                                                                                                  |
| **[status](https://github.com/stackadapt/coinmarketcap/wiki/Structures#status)** | object                                                                               | Standardized status object for API calls. |                                                                                                                                                                                  |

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
