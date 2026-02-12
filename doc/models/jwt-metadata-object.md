
# Jwt Metadata Object

Metadata objects.

*This model accepts additional fields of type object.*

## Structure

`JwtMetadataObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | - |
| `Type` | [`Type10?`](../../doc/models/type-10.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "type": "LOGICAL_TABLE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

