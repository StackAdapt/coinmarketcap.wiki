## Platform

| Name              | Type    | Description                                                                        |
|:------------------|:--------|:-----------------------------------------------------------------------------------|
| **id**            | integer | The unique CoinMarketCap ID for the parent platform cryptocurrency.                |
| **name**          | string  | The name of the parent platform cryptocurrency.                                    |
| **symbol**        | string  | The ticker symbol for the parent platform cryptocurrency.                          |
| **slug**          | string  | The web URL friendly shorthand version of the parent platform cryptocurrency name. |
| **token_address** | string  | The token address on the parent platform cryptocurrency.                           |

## Quote

| Name                           | Type   | Description                                                                                                                              |
|:-------------------------------|:-------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| **price**                      | number | Price in the specified currency.                                                                                                         |
| **volume_24h**                 | number | Rolling 24 hour adjusted volume in the specified currency.                                                                               |
| **volume_24h_reported**        | number | Rolling 24 hour reported volume in the specified currency. This field is only returned if requested through the `aux` request parameter. |
| **volume_7d**                  | number | Rolling 7 day adjusted volume in the specified currency. This field is only returned if requested through the `aux` request parameter.   |
| **volume_7d_reported**         | number | Rolling 7 day reported volume in the specified currency. This field is only returned if requested through the `aux` request parameter.   |
| **volume_30d**                 | number | Rolling 30 day adjusted volume in the specified currency. This field is only returned if requested through the `aux` request parameter.  |
| **volume_30d_reported**        | number | Rolling 30 day reported volume in the specified currency. This field is only returned if requested through the `aux` request parameter.  |
| **market_cap**                 | number | Market cap in the specified currency.                                                                                                    |
| **market_cap_by_total_supply** | number | The market cap by total supply. This field is only returned if requested through the `aux` request parameter.                            |
| **percent_change_1h**          | number | 1 hour change in the specified currency.                                                                                                 |
| **percent_change_24h**         | number | 24 hour change in the specified currency.                                                                                                |
| **percent_change_7d**          | number | 7 day change in the specified currency.                                                                                                  |
| **last_updated**               | string | Timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) of when the conversion currency's current value was referenced.           |

## Status

| Name              | Type    | Description                                                                                                                                                            |
|:------------------|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **timestamp**     | string  | Current timestamp [(ISO 8601)](https://en.wikipedia.org/wiki/ISO_8601) on the server.                                                                                  |
| **error_code**    | integer | An internal error code for the current error. If a unique platform error code is not available the HTTP status code is returned. `0` is returned if there is no error. |
| **error_message** | string  | An error message to go along with the error code. `null` is returned if there is no error.                                                                             |
| **elapsed**       | integer | Number of milliseconds taken to generate this response.                                                                                                                |
| **credit_count**  | integer | Number of API call credits that were used for this call.                                                                                                               |
| **notice**        | integer | Additional information about the API credit usage.                                                                                                                     |
