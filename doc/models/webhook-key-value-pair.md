
# Webhook Key Value Pair

Key-value pair for additional webhook headers.

*This model accepts additional fields of type object.*

## Structure

`WebhookKeyValuePair`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Required | Header name. |
| `MValue` | `string` | Required | Header value. |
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

