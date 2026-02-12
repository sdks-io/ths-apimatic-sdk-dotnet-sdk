
# Agent Conversation

*This model accepts additional fields of type object.*

## Structure

`AgentConversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConversationId` | `string` | Required | Unique identifier of the conversation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_id": "conversation_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

