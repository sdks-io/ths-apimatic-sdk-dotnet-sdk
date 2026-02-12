
# Regional Settings Input

*This model accepts additional fields of type object.*

## Structure

`RegionalSettingsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrencyFormat` | [`CurrencyFormat?`](../../doc/models/currency-format.md) | Optional | ISO code to be appended with currency values. |
| `UserLocale` | [`UserLocale?`](../../doc/models/user-locale.md) | Optional | Indicates the locale to be used for all formattings. |
| `NumberFormatLocale` | [`NumberFormatLocale?`](../../doc/models/number-format-locale.md) | Optional | Indicates the locale to be used for number formatting. |
| `DateFormatLocale` | [`DateFormatLocale?`](../../doc/models/date-format-locale.md) | Optional | Indicates the locale to be used for date formatting. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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

