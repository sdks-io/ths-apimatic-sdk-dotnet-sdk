
# Channel Validation Aws S3 Info

AWS S3 storage information returned from a validation step.

*This model accepts additional fields of type object.*

## Structure

`ChannelValidationAwsS3Info`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BucketName` | `string` | Optional | Name of the S3 bucket. |
| `FileName` | `string` | Optional | Name of the uploaded file. |
| `ObjectKey` | `string` | Optional | Key of the object in S3 storage. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bucket_name": "bucket_name2",
  "file_name": "file_name0",
  "object_key": "object_key2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

