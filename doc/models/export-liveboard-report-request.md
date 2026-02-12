
# Export Liveboard Report Request

*This model accepts additional fields of type object.*

## Structure

`ExportLiveboardReportRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | GUID or name of the Liveboard object. |
| `TabIdentifiers` | `List<string>` | Optional | GUID or name of the tab of the Liveboard object. <br/>  <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `PersonalisedViewIdentifier` | `string` | Optional | GUID or name of the personalised view of the Liveboard object. <br/>  <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `VisualizationIdentifiers` | `List<string>` | Optional | GUID or name of visualizations on the Liveboard. If this parameter is<br>not defined, the API returns a report with all visualizations saved on a Liveboard. |
| `TransientContent` | `string` | Optional | Transient content of the Liveboard. |
| `FileFormat` | [`FileFormat?`](../../doc/models/file-format.md) | Optional | Export file format.<br><br>**Default**: `FileFormat.PDF` |
| `RuntimeFilter` | `object` | Optional | JSON object with representing filter condition to apply filters at runtime. For example, {"col1": "region", "op1": "EQ", "val1": "northeast" }. You can add multiple keys by incrementing the number at the end, for example, col2, op2, val2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_filters). |
| `OverrideFilters` | `object` | Optional | Applied to the liveboard and overrides any filters already applied on the same columns in liveboard.<br>Following example illustrate different kinds of filters:<br>{<br>"override_filters": [<br>{<br>"column_name": "Color",<br>"generic_filter": {<br>"op": "IN",<br>"values": [<br>"almond",<br>"turquoise"<br>]<br>},<br>"negate": false<br>},<br>{<br>"column_name": "Commit Date",<br>"date_filter": {<br>"datePeriod": "HOUR",<br>"number": 3,<br>"type": "LAST_N_PERIOD",<br>"op": "EQ"<br>}<br>},<br>{<br>"column_name": "Sales",<br>"generic_filter": {<br>"op": "BW_INC",<br>"values": [<br>"100000",<br>"70000"<br>]<br>},<br>"negate": true<br>}<br>]<br>} |
| `RuntimeSort` | `object` | Optional | JSON string representing runtime sort. For example, {"sortCol1": "region", "asc1" : true}. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_sort). |
| `PdfOptions` | [`PdfOptionsInput`](../../doc/models/pdf-options-input.md) | Optional | Options for PDF export. |
| `PngOptions` | [`PngOptionsInput`](../../doc/models/png-options-input.md) | Optional | Options for PNG export. |
| `RuntimeParamOverride` | `object` | Optional | JSON object for setting values of parameters at runtime. For example, <code> {"param1": "Double List Param", "paramVal1": 0.5}</code>. You can add multiple keys by incrementing the number at the end, for example, param2, paramVal2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_parameters). |
| `RegionalSettings` | [`RegionalSettingsInput`](../../doc/models/regional-settings-input.md) | Optional | Options for specific region specific overrides to support date/number/string/currency formatting. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier6",
  "file_format": "PDF",
  "tab_identifiers": [
    "tab_identifiers6",
    "tab_identifiers5"
  ],
  "personalised_view_identifier": "personalised_view_identifier8",
  "visualization_identifiers": [
    "visualization_identifiers0"
  ],
  "transient_content": "transient_content8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

