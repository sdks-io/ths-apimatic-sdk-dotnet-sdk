
# Update Tag Request

*This model accepts additional fields of type object.*

## Structure

`UpdateTagRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the tag. |
| `Color` | `string` | Optional | Hex color code to be assigned to the tag. For example, #ff78a9. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "color": "color4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

