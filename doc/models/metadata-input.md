
# Metadata Input

*This model accepts additional fields of type object.*

## Structure

`MetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | - |
| `Type` | [`Type23?`](../../doc/models/type-23.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "LIVEBOARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

