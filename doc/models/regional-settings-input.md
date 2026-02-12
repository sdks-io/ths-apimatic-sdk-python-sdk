
# Regional Settings Input

*This model accepts additional fields of type Any.*

## Structure

`RegionalSettingsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency_format` | [`CurrencyFormat`](../../doc/models/currency-format.md) | Optional | ISO code to be appended with currency values. |
| `user_locale` | [`UserLocale`](../../doc/models/user-locale.md) | Optional | Indicates the locale to be used for all formattings. |
| `number_format_locale` | [`NumberFormatLocale`](../../doc/models/number-format-locale.md) | Optional | Indicates the locale to be used for number formatting. |
| `date_format_locale` | [`DateFormatLocale`](../../doc/models/date-format-locale.md) | Optional | Indicates the locale to be used for date formatting. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "currency_format": "CSK",
  "user_locale": "es-US",
  "number_format_locale": "zh-Hant",
  "date_format_locale": "es-US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

