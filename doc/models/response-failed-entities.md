
# Response Failed Entities

Wrapper for the failed entities, as they are inside a 'data' field in the response.

*This model accepts additional fields of type object.*

## Structure

`ResponseFailedEntities`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`List<ResponseFailedEntity>`](../../doc/models/response-failed-entity.md) | Required | - |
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

