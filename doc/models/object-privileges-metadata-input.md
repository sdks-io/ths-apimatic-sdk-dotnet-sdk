
# Object Privileges Metadata Input

*This model accepts additional fields of type object.*

## Structure

`ObjectPrivilegesMetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type6?`](../../doc/models/type-6.md) | Optional | Type of metadata object.<br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `Identifier` | `string` | Required | Unique ID or name of the metadata object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LOGICAL_TABLE",
  "identifier": "identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

