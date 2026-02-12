
# Update Webhook Configuration Request

*This model accepts additional fields of type object.*

## Structure

`UpdateWebhookConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the webhook configuration. |
| `Description` | `string` | Optional | Description of the webhook configuration. |
| `Url` | `string` | Optional | The webhook endpoint URL. |
| `UrlParams` | `object` | Optional | Additional URL parameters as key-value pairs. |
| `Events` | [`List<Event>`](../../doc/models/event.md) | Optional | List of events to subscribe to. |
| `Authentication` | [`WebhookAuthenticationInput`](../../doc/models/webhook-authentication-input.md) | Optional | Authorization configuration for the webhook. |
| `SignatureVerification` | [`WebhookSignatureVerificationInput`](../../doc/models/webhook-signature-verification-input.md) | Optional | Configuration for webhook signature verification. |
| `StorageDestination` | [`StorageDestinationInput`](../../doc/models/storage-destination-input.md) | Optional | Configuration for storage destination.<br>Example: {"storage_type": "AWS_S3", "storage_config": {"aws_s3_config": {"bucket_name": "my-webhook-files", "region": "us-west-2", "role_arn": "arn:aws:iam::123456789012:role/ThoughtSpotDeliveryRole", "external_id": "ts-webhook-a1b2c3d4-7890", "path_prefix": "thoughtspot-webhooks/"}}} <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `AdditionalHeaders` | [`List<WebhookKeyValuePairInput>`](../../doc/models/webhook-key-value-pair-input.md) | Optional | Additional headers as an array of key-value pairs.<br>Example: [{"key": "X-Custom-Header", "value": "custom_value"}] <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "description": "description0",
  "url": "url4",
  "url_params": {
    "key1": "val1",
    "key2": "val2"
  },
  "events": [
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

