
# Header Attribute Input

Attribute to update in a header.

*This model accepts additional fields of type object.*

## Structure

`HeaderAttributeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Attribute name to be updated. |
| `MValue` | `string` | Required | Attribute's new value. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "value": "value2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

