
# Response Schedule

*This model accepts additional fields of type object.*

## Structure

`ResponseSchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Author` | [`Author`](../../doc/models/author.md) | Required | Author of the schedule. |
| `CreationTimeInMillis` | `object` | Required | Schedule creation time in milliseconds. |
| `Description` | `string` | Optional | Description of the job. |
| `FileFormat` | `string` | Required | Export file format. |
| `Frequency` | [`Frequency`](../../doc/models/frequency.md) | Required | Configuration of schedule with cron expression |
| `Id` | `string` | Required | GUID of the scheduled job. |
| `LiveboardOptions` | [`LiveboardOptions`](../../doc/models/liveboard-options.md) | Optional | Options to specify details of Liveboard. |
| `Metadata` | [`MetadataResponse`](../../doc/models/metadata-response.md) | Required | - |
| `Name` | `string` | Required | Name of the scheduled job. |
| `PdfOptions` | [`PdfOptions`](../../doc/models/pdf-options.md) | Optional | Options for PDF export. |
| `RecipientDetails` | [`RecipientDetails`](../../doc/models/recipient-details.md) | Required | Recipient configuration which includes email address, ID or name of the users and groups. |
| `Status` | `string` | Optional | Status of the job |
| `TimeZone` | `string` | Required | Time zone |
| `HistoryRuns` | [`List<ResponseScheduleRun>`](../../doc/models/response-schedule-run.md) | Optional | Schedule runs history records. |
| `PersonalisedViewId` | `string` | Optional | Personalised view id of the liveboard to be scheduled. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "author": {
    "id": "id0",
    "name": "name0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creation_time_in_millis": {
    "key1": "val1",
    "key2": "val2"
  },
  "file_format": "file_format4",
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
  "id": "id8",
  "metadata": {
    "id": "id6",
    "type": "LIVEBOARD",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "name8",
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
  "time_zone": "time_zone0",
  "description": "description2",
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
  "status": "status0",
  "history_runs": [
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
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

