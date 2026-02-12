
# Eureka Decompose Query Response

*This model accepts additional fields of type object.*

## Structure

`EurekaDecomposeQueryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DecomposedQueryResponse` | [`EurekaLlmDecomposeQueryResponse`](../../doc/models/eureka-llm-decompose-query-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "decomposedQueryResponse": {
    "decomposedQueries": [
      {
        "query": "query2",
        "worksheetId": "worksheetId6",
        "worksheetName": "worksheetName4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "query": "query2",
        "worksheetId": "worksheetId6",
        "worksheetName": "worksheetName4",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

