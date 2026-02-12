
# Webhook Auth Api Key

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthApiKey`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Required | The header or query parameter name for the API key. |
| `MValue` | `string` | Required | The API key value. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key6",
  "value": "value8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

