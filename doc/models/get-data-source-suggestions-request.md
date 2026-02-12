
# Get Data Source Suggestions Request

*This model accepts additional fields of type object.*

## Structure

`GetDataSourceSuggestionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Query` | `string` | Required | User query used to suggest data sources. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

