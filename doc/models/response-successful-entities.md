
# Response Successful Entities

Wrapper for the successful entities, as they are inside a 'data' field in the response.

*This model accepts additional fields of type object.*

## Structure

`ResponseSuccessfulEntities`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`List<ResponseSuccessfulEntity>`](../../doc/models/response-successful-entity.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": "id0",
      "name": "name0",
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

