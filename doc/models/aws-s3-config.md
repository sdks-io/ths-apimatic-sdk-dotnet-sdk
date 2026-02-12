
# Aws S3 Config

AWS S3 storage configuration details.

*This model accepts additional fields of type object.*

## Structure

`AwsS3Config`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BucketName` | `string` | Required | Name of the S3 bucket where webhook payloads are stored. |
| `Region` | `string` | Required | AWS region where the S3 bucket is located. |
| `RoleArn` | `string` | Required | ARN of the IAM role used for S3 access. |
| `ExternalId` | `string` | Optional | External ID for secure cross-account role assumption. |
| `PathPrefix` | `string` | Optional | Path prefix for organizing objects within the bucket. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bucket_name": "bucket_name2",
  "region": "region4",
  "role_arn": "role_arn8",
  "external_id": "external_id4",
  "path_prefix": "path_prefix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

