
# Search Commits Request

*This model accepts additional fields of type object.*

## Structure

`SearchCommitsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | Unique ID or name of the metadata. |
| `MetadataType` | [`MetadataType7?`](../../doc/models/metadata-type-7.md) | Optional | Type of metadata. |
| `BranchName` | `string` | Optional | Name of the branch from which commit history needs to be displayed.<br><br>Note: If no branch_name is specified, then commits will be returned for the default branch for this configuration. |
| `RecordOffset` | `int?` | Optional | Record offset point in the commit history to display the response.<br><br>Note: If no record offset is specified, the beginning of the record will be considered. |
| `RecordSize` | `int?` | Optional | Number of history records from record offset point to be displayed in the response.<br><br>Note: If no record size is specified, then all the records will be considered. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier2",
  "metadata_type": "LIVEBOARD",
  "branch_name": "branch_name8",
  "record_offset": 206,
  "record_size": 214,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

