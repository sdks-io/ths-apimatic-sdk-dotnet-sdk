
# Context Payload V2 Input

*This model accepts additional fields of type object.*

## Structure

`ContextPayloadV2Input`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type26?`](../../doc/models/type-26.md) | Optional | Type of the context. |
| `AnswerContext` | [`AnswerContextInput`](../../doc/models/answer-context-input.md) | Optional | - |
| `LiveboardContext` | [`LbContextInput`](../../doc/models/lb-context-input.md) | Optional | - |
| `DataSourceContext` | [`DataSourceContextInput`](../../doc/models/data-source-context-input.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "liveboard",
  "answer_context": {
    "session_identifier": "session_identifier2",
    "generation_number": 48,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "liveboard_context": {
    "liveboard_identifier": "liveboard_identifier4",
    "visualization_identifier": "visualization_identifier6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "data_source_context": {
    "guid": "guid4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

