
# Metadata Response

*This model accepts additional fields of type object.*

## Structure

`MetadataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | - |
| `Id` | `string` | Required | - |
| `Type` | `string` | Required, Constant | **Value**: `"LIVEBOARD"` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "type": "LIVEBOARD",
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

