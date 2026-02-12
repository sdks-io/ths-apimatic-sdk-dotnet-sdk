
# Eureka Get Relevant Questions Response

*This model accepts additional fields of type object.*

## Structure

`EurekaGetRelevantQuestionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RelevantQuestions` | [`List<EurekaRelevantQuestion>`](../../doc/models/eureka-relevant-question.md) | Optional | List of relevant questions that can be run on their respective data sources. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "relevant_questions": [
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

