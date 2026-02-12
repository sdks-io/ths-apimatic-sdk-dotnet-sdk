
# Script Src Urls Input

Input for script-src CSP settings.

*This model accepts additional fields of type object.*

## Structure

`ScriptSrcUrlsInput`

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
    "urls9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

