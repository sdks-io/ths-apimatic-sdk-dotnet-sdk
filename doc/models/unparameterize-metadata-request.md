
# Unparameterize Metadata Request

*This model accepts additional fields of type object.*

## Structure

`UnparameterizeMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataType` | [`MetadataType4?`](../../doc/models/metadata-type-4.md) | Optional | Type of metadata object to unparameterize. |
| `MetadataIdentifier` | `string` | Required | Unique ID or name of the metadata object to unparameterize. |
| `FieldType` | [`FieldType1`](../../doc/models/field-type-1.md) | Required | Type of field in the metadata to unparameterize. |
| `FieldName` | `string` | Required | Name of the field which needs to be unparameterized. |
| `MValue` | `string` | Required | The value to use in place of the variable for the field |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_type": "LOGICAL_TABLE",
  "metadata_identifier": "metadata_identifier4",
  "field_type": "ATTRIBUTE",
  "field_name": "field_name8",
  "value": "value6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

