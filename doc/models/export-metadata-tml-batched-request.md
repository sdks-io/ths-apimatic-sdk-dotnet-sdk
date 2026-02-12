
# Export Metadata Tml Batched Request

*This model accepts additional fields of type object.*

## Structure

`ExportMetadataTmlBatchedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataType` | [`MetadataType2`](../../doc/models/metadata-type-2.md) | Required | Type of metadata object to export, can be one of USER \| ROLE \| USER_GROUP |
| `BatchOffset` | `int?` | Optional | Indicates the position within the complete set from where the API should begin returning objects.<br><br>**Default**: `0` |
| `BatchSize` | `int?` | Optional | Determines the number of objects or items to be retrieved in a single request.<br><br>**Default**: `20` |
| `EdocFormat` | [`EdocFormat1?`](../../doc/models/edoc-format-1.md) | Optional | TML EDOC content format.<br><br>**Default**: `EdocFormat1.JSON` |
| `ExportDependent` | `bool?` | Optional | Indicates whether to export dependent metadata objects of specified metadata objects.<br><br>**Default**: `false` |
| `AllOrgsOverride` | `bool?` | Optional | Indicates whether to export is happening from all orgs context.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_type": "USER",
  "batch_offset": 0,
  "batch_size": 20,
  "edoc_format": "JSON",
  "export_dependent": false,
  "all_orgs_override": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

