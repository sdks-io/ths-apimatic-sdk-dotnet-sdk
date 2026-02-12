
# Ai Context

*This model accepts additional fields of type object.*

## Structure

`AiContext`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Instructions` | `List<string>` | Optional | User specific text instructions sent to AI system for processing the query. |
| `Content` | `List<string>` | Optional | User provided content like text data, csv data as a string message to provide context & potentially improve the quality of the response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "instructions": [
    "instructions1"
  ],
  "content": [
    "content8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

