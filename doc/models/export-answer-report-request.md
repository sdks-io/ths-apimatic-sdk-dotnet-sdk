
# Export Answer Report Request

*This model accepts additional fields of type object.*

## Structure

`ExportAnswerReportRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Optional | Unique ID or name of the metadata object. |
| `SessionIdentifier` | `string` | Optional | Unique ID of the answer session. |
| `GenerationNumber` | `int?` | Optional | Generation number of the answer session. |
| `FileFormat` | [`FileFormat?`](../../doc/models/file-format.md) | Optional | Export file format.<br><br>**Default**: `FileFormat.CSV` |
| `RuntimeFilter` | `object` | Optional | JSON string representing runtime filter.<br>{ col1:region, op1: EQ, val1: northeast } |
| `RuntimeSort` | `object` | Optional | JSON string representing runtime sort.<br>{ sortCol1: region, asc1 :true, sortCol2 : date } |
| `RuntimeParamOverride` | `object` | Optional | JSON object for setting values of parameters in runtime. |
| `RegionalSettings` | [`RegionalSettingsInput`](../../doc/models/regional-settings-input.md) | Optional | Options for specific region specific overrides to support date/number/string/currency formatting. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file_format": "CSV",
  "metadata_identifier": "metadata_identifier6",
  "session_identifier": "session_identifier6",
  "generation_number": 20,
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

