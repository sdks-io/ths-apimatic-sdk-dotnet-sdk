
# Liveboard Content

*This model accepts additional fields of type object.*

## Structure

`LiveboardContent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AvailableDataRowCount` | `int` | Required | Total available data row count. |
| `ColumnNames` | `List<string>` | Required | Name of the columns. |
| `DataRows` | `object` | Required | Rows of data set. |
| `RecordOffset` | `int` | Required | The starting record number from where the records should be included. |
| `RecordSize` | `int` | Required | The number of records that should be included. |
| `ReturnedDataRowCount` | `int` | Required | Total returned data row count. |
| `SamplingRatio` | `double` | Required | Sampling ratio (0 to 1). If the query was sampled, it is the ratio of keys returned in the data set to the total number of keys expected in the query. If the value is 1.0, this means that the complete result is returned. |
| `VisualizationId` | `string` | Optional | Unique ID of the visualization. |
| `VisualizationName` | `string` | Optional | Name of the visualization. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "available_data_row_count": 88,
  "column_names": [
    "column_names5",
    "column_names6"
  ],
  "data_rows": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "record_offset": 192,
  "record_size": 200,
  "returned_data_row_count": 220,
  "sampling_ratio": 99.4,
  "visualization_id": "visualization_id2",
  "visualization_name": "visualization_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

