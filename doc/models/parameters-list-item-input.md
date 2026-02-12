
# Parameters List Item Input

*This model accepts additional fields of type object.*

## Structure

`ParametersListItemInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Optional | Key for the url query parameter |
| `MValue` | `string` | Optional | Value for the url query parameter |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key0",
  "value": "value2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

