
# Script Src Urls

Script-src CSP settings.

*This model accepts additional fields of type object.*

## Structure

`ScriptSrcUrls`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Enabled` | `bool?` | Optional | Whether script-src customization is enabled. |
| `Urls` | `List<string>` | Optional | Allowed URLs for script-src directive. Can only be set if enabled is true. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "enabled": false,
  "urls": [
    "urls5",
    "urls6",
    "urls7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

