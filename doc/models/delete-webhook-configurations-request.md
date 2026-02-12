
# Delete Webhook Configurations Request

*This model accepts additional fields of type object.*

## Structure

`DeleteWebhookConfigurationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WebhookIdentifiers` | `List<string>` | Required | List of webhook identifiers to delete. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "webhook_identifiers": [
    "webhook_identifiers7",
    "webhook_identifiers8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

