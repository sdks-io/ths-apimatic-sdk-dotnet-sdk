
# Liveboard Data Response

*This model accepts additional fields of type object.*

## Structure

`LiveboardDataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataId` | `string` | Required | The unique identifier of the object |
| `MetadataName` | `string` | Required | Name of the metadata object |
| `Contents` | [`List<LiveboardContent>`](../../doc/models/liveboard-content.md) | Required | Data content of metadata objects |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id0",
  "metadata_name": "metadata_name0",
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
      "visualization_id": "visualization_id6",
      "visualization_name": "visualization_name0",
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

