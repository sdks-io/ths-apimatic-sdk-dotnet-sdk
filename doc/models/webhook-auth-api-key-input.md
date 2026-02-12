
# Webhook Auth Api Key Input

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthApiKeyInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Required | The header or query parameter name for the API key. |
| `MValue` | `string` | Required | The API key value. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key4",
  "value": "value6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

