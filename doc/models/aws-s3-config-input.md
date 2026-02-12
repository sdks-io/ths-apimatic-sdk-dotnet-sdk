
# Aws S3 Config Input

Input type for AWS S3 storage configuration.

*This model accepts additional fields of type object.*

## Structure

`AwsS3ConfigInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BucketName` | `string` | Required | Name of the S3 bucket where webhook payloads will be stored.<br>Example: "my-webhook-files" |
| `Region` | `string` | Required | AWS region where the S3 bucket is located.<br>Example: "us-west-2" |
| `RoleArn` | `string` | Required | ARN of the IAM role to assume for S3 access.<br>Example: "arn:aws:iam::123456789012:role/ThoughtSpotDeliveryRole" |
| `ExternalId` | `string` | Optional | External ID for secure cross-account role assumption.<br>Example: "ts-webhook-a1b2c3d4-7890" |
| `PathPrefix` | `string` | Optional | Optional path prefix for organizing objects within the bucket.<br>Example: "thoughtspot-webhooks/" |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bucket_name": "bucket_name0",
  "region": "region2",
  "role_arn": "role_arn0",
  "external_id": "external_id2",
  "path_prefix": "path_prefix2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

