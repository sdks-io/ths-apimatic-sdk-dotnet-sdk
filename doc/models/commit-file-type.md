
# Commit File Type

*This model accepts additional fields of type object.*

## Structure

`CommitFileType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FileName` | `string` | Required | Name of the file deployed |
| `StatusCode` | `string` | Required | Indicates the status of deployment for the file |
| `StatusMessage` | `string` | Optional | Any error or warning with the deployment |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name2",
  "status_code": "status_code6",
  "status_message": "status_message2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

