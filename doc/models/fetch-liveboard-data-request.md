
# Fetch Liveboard Data Request

*This model accepts additional fields of type object.*

## Structure

`FetchLiveboardDataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | GUID or name of the Liveboard. |
| `VisualizationIdentifiers` | `List<string>` | Optional | GUIDs or names of the visualizations on the Liveboard. |
| `TransientContent` | `string` | Optional | Transient content of the Liveboard. |
| `DataFormat` | [`DataFormat?`](../../doc/models/data-format.md) | Optional | JSON output in compact or full format. The FULL option is available in 9.12.5.cl or later.<br><br>**Default**: `DataFormat.COMPACT` |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records to include in a batch.<br><br>**Default**: `10` |
| `RuntimeFilter` | `object` | Optional | JSON object with representing filter condition to apply filters at runtime. For example, <code> {"col1": "item type", "op1": "EQ", "val1": "Bags"} </code>. You can add multiple keys by incrementing the number at the end, for example, col2, op2, val2, and col3, op3, val3. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_filters). |
| `RuntimeSort` | `object` | Optional | JSON object representing columns to sort data at runtime. For example, <code> {"sortCol1": "sales", "asc1": true} </code>. You can add multiple keys by incrementing the number at the end, for example, sortCol1, asc2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_sort). |
| `RuntimeParamOverride` | `object` | Optional | JSON object for setting values of parameters at runtime. For example, <code> {"param1": "Double List Param", "paramVal1": 0.5}</code>. You can add multiple keys by incrementing the number at the end, for example, param2, paramVal2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_parameters). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier8",
  "data_format": "COMPACT",
  "record_offset": 0,
  "record_size": 10,
  "visualization_identifiers": [
    "visualization_identifiers8"
  ],
  "transient_content": "transient_content6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

