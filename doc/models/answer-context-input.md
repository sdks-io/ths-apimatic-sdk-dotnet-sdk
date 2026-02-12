
# Answer Context Input

*This model accepts additional fields of type object.*

## Structure

`AnswerContextInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionIdentifier` | `string` | Required | Unique identifier of the answer session. |
| `GenerationNumber` | `int` | Required | Generation number of the answer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "session_identifier": "session_identifier4",
  "generation_number": 160,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

