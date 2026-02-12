
# Response Incomplete Entities

Wrapper for the incomplete entities, as they are inside a 'data' field in the response.

*This model accepts additional fields of type object.*

## Structure

`ResponseIncompleteEntities`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`List<ResponseIncompleteEntity>`](../../doc/models/response-incomplete-entity.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": "id0",
      "name": "name0",
      "error": "error4",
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

