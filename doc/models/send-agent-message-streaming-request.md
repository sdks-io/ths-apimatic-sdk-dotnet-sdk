
# Send Agent Message Streaming Request

*This model accepts additional fields of type object.*

## Structure

`SendAgentMessageStreamingRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConversationIdentifier` | `string` | Required | Unique identifier for the conversation (used to track context) |
| `Messages` | `List<string>` | Required | messages to be sent to the agent |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_identifier": "conversation_identifier0",
  "messages": [
    "messages0",
    "messages1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

