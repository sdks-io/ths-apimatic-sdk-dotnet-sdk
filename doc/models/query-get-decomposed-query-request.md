
# Query Get Decomposed Query Request

*This model accepts additional fields of type object.*

## Structure

`QueryGetDecomposedQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AnswerIds` | `List<string>` | Optional | List of answer unique identifiers (GUIDs) whose data will be used to guide the response. |
| `Content` | `List<string>` | Optional | User provided content like text data, csv data as a string message to provide context & potentially improve the quality of the response. |
| `ConversationId` | `string` | Optional | Unique identifier to denote current conversation. |
| `LiveboardIds` | `List<string>` | Optional | List of liveboard unique identifiers (GUIDs) whose data will be used to guide the response. |
| `MaxDecomposedQueries` | `int?` | Optional | Maximum number of decomposed queries that is allowed in the response, default = 5. |
| `NlsRequest` | [`InputEurekaNlsRequest`](../../doc/models/input-eureka-nls-request.md) | Optional | NLSRequest object containing user query & instructions. |
| `WorksheetIds` | `List<string>` | Optional | List of worksheetIds to provide context for decomposing user query into analytical queries that can be run on them. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "answerIds": [
    "answerIds2",
    "answerIds3",
    "answerIds4"
  ],
  "content": [
    "content6",
    "content7"
  ],
  "conversationId": "conversationId4",
  "liveboardIds": [
    "liveboardIds2"
  ],
  "maxDecomposedQueries": 212,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

