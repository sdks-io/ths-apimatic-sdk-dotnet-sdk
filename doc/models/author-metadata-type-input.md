
# Author Metadata Type Input

MetadataType InputType used in Author API's

*This model accepts additional fields of type object.*

## Structure

`AuthorMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type20?`](../../doc/models/type-20.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `Identifier` | `string` | Required | Unique ID or name of the metadata object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LOGICAL_TABLE",
  "identifier": "identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

