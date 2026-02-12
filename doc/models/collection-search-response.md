
# Collection Search Response

Response object for search collections operation.

*This model accepts additional fields of type object.*

## Structure

`CollectionSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Collections` | [`List<Collection>`](../../doc/models/collection.md) | Required | List of collections matching the search criteria. |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records are included. |
| `RecordSize` | `int?` | Optional | The number of records returned. |
| `IsLastBatch` | `bool?` | Optional | Indicates if this is the last batch of results. |
| `Count` | `int?` | Optional | Total count of records returned. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "collections": [
    {
      "id": "id2",
      "name": "name2",
      "description": "description2",
      "metadata": [
        {
          "type": "type6",
          "identifiers": [
            {
              "identifier": "identifier8",
              "name": "name4",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            {
              "identifier": "identifier8",
              "name": "name4",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            {
              "identifier": "identifier8",
              "name": "name4",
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
      ],
      "created_at": "created_at0",
      "updated_at": "updated_at8",
      "author_name": "author_name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "record_offset": 114,
  "record_size": 122,
  "is_last_batch": false,
  "count": 112,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

