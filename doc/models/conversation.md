
# Conversation

*This model accepts additional fields of type object.*

## Structure

`Conversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConversationIdentifier` | `string` | Required | Unique identifier of the conversation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_identifier": "conversation_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

