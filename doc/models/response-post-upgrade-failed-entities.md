
# Response Post Upgrade Failed Entities

Wrapper for the post-upgrade failed entities, as they are inside a 'data' field in the response.

*This model accepts additional fields of type object.*

## Structure

`ResponsePostUpgradeFailedEntities`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`List<ResponsePostUpgradeFailedEntity>`](../../doc/models/response-post-upgrade-failed-entity.md) | Required | - |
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

