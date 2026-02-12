
# Metadata Object

*This model accepts additional fields of type object.*

## Structure

`MetadataObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Required | Unique ID or name of the metadata |
| `Type` | [`Type22?`](../../doc/models/type-22.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier8",
  "type": "LOGICAL_TABLE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

