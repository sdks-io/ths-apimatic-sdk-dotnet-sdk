
# Reverted Metadata

*This model accepts additional fields of type object.*

## Structure

`RevertedMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FileName` | `string` | Required | Name of the file deployed |
| `MetadataName` | `string` | Required | Name of the metadata object |
| `MetadataType` | `string` | Required | Type of the metadata object |
| `StatusCode` | `string` | Required | Indicates the status of deployment for the file |
| `StatusMessage` | `string` | Required | Any error or warning with the deployment |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name6",
  "metadata_name": "metadata_name2",
  "metadata_type": "metadata_type0",
  "status_code": "status_code2",
  "status_message": "status_message6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

