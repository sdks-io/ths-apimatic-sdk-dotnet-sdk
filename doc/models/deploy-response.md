
# Deploy Response

*This model accepts additional fields of type object.*

## Structure

`DeployResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FileName` | `string` | Optional | Name of the file deployed |
| `MetadataName` | `string` | Optional | Name of the metadata object |
| `MetadataType` | `string` | Optional | Type of the metadata object |
| `StatusCode` | `string` | Optional | Indicates the status of deployment for the file |
| `StatusMessage` | `string` | Optional | Any error or warning with the deployment |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name0",
  "metadata_name": "metadata_name8",
  "metadata_type": "metadata_type6",
  "status_code": "status_code8",
  "status_message": "status_message0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

