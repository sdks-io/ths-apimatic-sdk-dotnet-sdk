
# Search Data Response

Response format associated with the search data API.

*This model accepts additional fields of type object.*

## Structure

`SearchDataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Contents` | [`List<AnswerContent>`](../../doc/models/answer-content.md) | Required | Data content of metadata objects |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "contents": [
    {
      "available_data_row_count": 130,
      "column_names": [
        "column_names3",
        "column_names2",
        "column_names1"
      ],
      "data_rows": [
        {
          "key1": "val1",
          "key2": "val2"
        },
        {
          "key1": "val1",
          "key2": "val2"
        },
        {
          "key1": "val1",
          "key2": "val2"
        }
      ],
      "record_offset": 150,
      "record_size": 158,
      "returned_data_row_count": 178,
      "sampling_ratio": 47.78,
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

