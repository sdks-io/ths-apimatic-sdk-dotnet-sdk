
# Channel Validation Detail

Validation detail result for a sub-step.

*This model accepts additional fields of type object.*

## Structure

`ChannelValidationDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ValidationStep` | [`ValidationStep`](../../doc/models/validation-step.md) | Required | The validation step that was performed. |
| `Status` | [`Status2`](../../doc/models/status-2.md) | Required | Status of this validation step. |
| `HttpStatus` | `int?` | Optional | HTTP status code returned by the channel (if applicable). |
| `ErrorMessage` | `string` | Optional | Error message from the channel or validation process. |
| `AwsS3Info` | [`ChannelValidationAwsS3Info`](../../doc/models/channel-validation-aws-s3-info.md) | Optional | AWS S3 storage information returned from a validation step. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "validation_step": "HTTP_CONNECTION_CHECK",
  "status": "SUCCESS",
  "http_status": 110,
  "error_message": "error_message2",
  "aws_s3_info": {
    "bucket_name": "bucket_name0",
    "file_name": "file_name2",
    "object_key": "object_key0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

