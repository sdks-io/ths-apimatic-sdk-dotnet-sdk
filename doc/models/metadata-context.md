
# Metadata Context

*This model accepts additional fields of type object.*

## Structure

`MetadataContext`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DataSourceIdentifiers` | `List<string>` | Optional | List of data_source_identifiers to provide context for breaking down user query into analytical queries that can be run on them. |
| `AnswerIdentifiers` | `List<string>` | Optional | List of answer unique identifiers (GUIDs) whose data will be used to guide the response. |
| `ConversationIdentifier` | `string` | Optional | Unique identifier to denote current conversation. |
| `LiveboardIdentifiers` | `List<string>` | Optional | List of liveboard unique identifiers (GUIDs) whose data will be used to guide the response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data_source_identifiers": [
    "data_source_identifiers8",
    "data_source_identifiers9"
  ],
  "answer_identifiers": [
    "answer_identifiers1",
    "answer_identifiers2",
    "answer_identifiers3"
  ],
  "conversation_identifier": "conversation_identifier0",
  "liveboard_identifiers": [
    "liveboard_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

