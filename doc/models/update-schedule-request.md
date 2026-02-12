
# Update Schedule Request

*This model accepts additional fields of type object.*

## Structure

`UpdateScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the scheduled job. |
| `Description` | `string` | Optional | Description of the scheduled job. |
| `MetadataType` | [`MetadataType5?`](../../doc/models/metadata-type-5.md) | Optional | Type of metadata object. |
| `MetadataIdentifier` | `string` | Optional | Unique ID or name of the metadata object. |
| `FileFormat` | [`FileFormat2?`](../../doc/models/file-format-2.md) | Optional | Export file format. |
| `LiveboardOptions` | [`LiveboardOptionsInput`](../../doc/models/liveboard-options-input.md) | Optional | Options to specify the details of a Liveboard. |
| `PdfOptions` | [`SchedulesPdfOptionsInput`](../../doc/models/schedules-pdf-options-input.md) | Optional | Options for PDF export. |
| `TimeZone` | [`TimeZone?`](../../doc/models/time-zone.md) | Optional | Time zone |
| `Frequency` | [`FrequencyInput`](../../doc/models/frequency-input.md) | Optional | Frequency of the scheduled job run. |
| `RecipientDetails` | [`RecipientDetailsInput`](../../doc/models/recipient-details-input.md) | Optional | Recipients of the scheduled job notifications. You can add the ID or name of the ThoughtSpot users or groups as recipients in the `principals` array. If a recipient is not a ThoughtSpot user, specify email address. |
| `Status` | [`Status4?`](../../doc/models/status-4.md) | Optional | Status of the schedule |
| `PersonalisedViewId` | `string` | Optional | Personalised view id of the liveboard to be scheduled. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "description": "description0",
  "metadata_type": "LIVEBOARD",
  "metadata_identifier": "metadata_identifier8",
  "file_format": "PDF",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

