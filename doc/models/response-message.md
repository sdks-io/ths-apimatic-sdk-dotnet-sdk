
# Response Message

*This model accepts additional fields of type object.*

## Structure

`ResponseMessage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionIdentifier` | `string` | Optional | Unique identifier of the generated response. |
| `GenerationNumber` | `int?` | Optional | Generate number of the response. |
| `MessageType` | `string` | Required, Constant | Type of the generated response.<br><br>**Value**: `"TSAnswer"` |
| `VisualizationType` | [`VisualizationType?`](../../doc/models/visualization-type.md) | Optional | Generated visualization type. |
| `Tokens` | `string` | Optional | Tokens for the response. |
| `DisplayTokens` | `string` | Optional | User friendly tokens for the response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "message_type": "TSAnswer",
  "session_identifier": "session_identifier2",
  "generation_number": 64,
  "visualization_type": "Chart",
  "tokens": "tokens4",
  "display_tokens": "display_tokens8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

