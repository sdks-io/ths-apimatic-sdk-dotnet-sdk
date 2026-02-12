
# Parameterize Metadata Request

*This model accepts additional fields of type object.*

## Structure

`ParameterizeMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataType` | [`MetadataType3?`](../../doc/models/metadata-type-3.md) | Optional | Type of metadata object to parameterize. |
| `MetadataIdentifier` | `string` | Required | Unique ID or name of the metadata object to parameterize. |
| `FieldType` | [`FieldType`](../../doc/models/field-type.md) | Required | Type of field in the metadata to parameterize. |
| `FieldName` | `string` | Required | Name of the field which needs to be parameterized. |
| `VariableIdentifier` | `string` | Required | Unique ID or name of the variable to use for parameterization |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_type": "CONNECTION_CONFIG",
  "metadata_identifier": "metadata_identifier2",
  "field_type": "ATTRIBUTE",
  "field_name": "field_name0",
  "variable_identifier": "variable_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

