
# Send Agent Message Request

*This model accepts additional fields of type object.*

## Structure

`SendAgentMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Messages` | `List<string>` | Required | messages to be sent to the agent |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "messages": [
    "messages6",
    "messages7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

