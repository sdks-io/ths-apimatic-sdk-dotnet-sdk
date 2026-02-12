
# Webhook Key Value Pair Input

Key-value pair input for additional webhook headers.

*This model accepts additional fields of type object.*

## Structure

`WebhookKeyValuePairInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Required | Header name. |
| `MValue` | `string` | Required | Header value. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key8",
  "value": "value0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

