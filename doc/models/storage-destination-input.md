
# Storage Destination Input

Input type for storage destination configuration.

*This model accepts additional fields of type object.*

## Structure

`StorageDestinationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StorageType` | `string` | Required, Constant | Type of storage destination.<br>Example: "AWS_S3"<br><br>**Value**: `"AWS_S3"` |
| `StorageConfig` | [`StorageConfigInput`](../../doc/models/storage-config-input.md) | Required | Input type for storage configuration. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "storage_type": "AWS_S3",
  "storage_config": {
    "aws_s3_config": {
      "bucket_name": "bucket_name4",
      "region": "region6",
      "role_arn": "role_arn6",
      "external_id": "external_id6",
      "path_prefix": "path_prefix6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

