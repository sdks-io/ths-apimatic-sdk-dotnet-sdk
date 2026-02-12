
# Eureka Llm Suggested Query

*This model accepts additional fields of type object.*

## Structure

`EurekaLlmSuggestedQuery`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Query` | `string` | Optional | NL query that can be run using spotter aka natural language search to get an AI generated answer. |
| `WorksheetId` | `string` | Optional | Unique identifier of the worksheet on which this query can be run on. |
| `WorksheetName` | `string` | Optional | Display name of the worksheet on which this query can be run on. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "worksheetId": "worksheetId2",
  "worksheetName": "worksheetName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

