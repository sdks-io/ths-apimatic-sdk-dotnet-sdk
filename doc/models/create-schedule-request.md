
# Create Schedule Request

*This model accepts additional fields of type object.*

## Structure

`CreateScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the scheduled job. |
| `Description` | `string` | Required | Description of the job. |
| `MetadataType` | `string` | Required, Constant | Type of the metadata object.<br><br>**Value**: `"LIVEBOARD"` |
| `MetadataIdentifier` | `string` | Required | Unique ID or name of the metadata object. |
| `FileFormat` | [`FileFormat2?`](../../doc/models/file-format-2.md) | Optional | Export file format.<br><br>**Default**: `FileFormat2.PDF` |
| `LiveboardOptions` | [`LiveboardOptionsInput`](../../doc/models/liveboard-options-input.md) | Optional | Options to specify details of Liveboard. |
| `PdfOptions` | [`SchedulesPdfOptionsInput`](../../doc/models/schedules-pdf-options-input.md) | Optional | PDF layout and orientation settings. Applicable only if the `file_format` is specified as `PDF`. |
| `TimeZone` | [`TimeZone`](../../doc/models/time-zone.md) | Required | Time zone<br><br>**Default**: `TimeZone.Enum_AmericaLos_Angeles` |
| `Frequency` | [`FrequencyInput`](../../doc/models/frequency-input.md) | Optional | Frequency settings for the scheduled job. |
| `RecipientDetails` | [`RecipientDetailsInput`](../../doc/models/recipient-details-input.md) | Required | Recipients of the scheduled job notifications. Add the GUID or name of the ThoughtSpot users or groups as recipients in the `principals` array. If a recipient is not a ThoughtSpot user, specify email address. |
| `PersonalisedViewId` | `string` | Optional | Personalised view id of the liveboard to be scheduled. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name2",
  "description": "description2",
  "metadata_type": "LIVEBOARD",
  "metadata_identifier": "metadata_identifier6",
  "file_format": "PDF",
  "time_zone": "America/Los_Angeles",
  "recipient_details": {
    "emails": [
      "emails3"
    ],
    "principals": [
      {
        "identifier": "identifier6",
        "type": "type4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "identifier": "identifier6",
        "type": "type4",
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
  },
  "liveboard_options": {
    "visualization_identifiers": [
      "visualization_identifiers2"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "pdf_options": {
    "complete_liveboard": false,
    "include_cover_page": false,
    "include_custom_logo": false,
    "include_filter_page": false,
    "include_page_number": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "frequency": {
    "cron_expression": {
      "day_of_month": "day_of_month2",
      "day_of_week": "day_of_week8",
      "hour": "hour2",
      "minute": "minute2",
      "month": "month2",
      "second": "second2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "personalised_view_id": "personalised_view_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

