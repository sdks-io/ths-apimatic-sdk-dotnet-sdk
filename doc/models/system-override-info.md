
# System Override Info

*This model accepts additional fields of type object.*

## Structure

`SystemOverrideInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConfigOverrideInfo` | `object` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "config_override_info": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

