
# Favorite Metadata Input

*This model accepts additional fields of type object.*

## Structure

`FavoriteMetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Unique ID or name of the metadata object. |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | Type of metadata object.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "type": "LIVEBOARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

