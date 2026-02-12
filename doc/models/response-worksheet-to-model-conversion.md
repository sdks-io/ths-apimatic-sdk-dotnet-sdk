
# Response Worksheet to Model Conversion

Name of the conversion process, which involves converting worksheets to models.

*This model accepts additional fields of type object.*

## Structure

`ResponseWorksheetToModelConversion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `SuccessCount` | `int` | Required | The number of worksheets successfully converted to models. |
| `FailureCount` | `int` | Required | The number of worksheets that failed to convert. |
| `IncompleteCount` | `int` | Required | The number of worksheets that were incomplete during the conversion process. |
| `PostUpgradeFailedCount` | `int` | Required | The number of worksheets that failed after an upgrade during the conversion process. |
| `TotalTimeInMillis` | `int` | Required | The total time taken to complete the conversion process in milliseconds. |
| `SuccessfulEntities` | [`ResponseSuccessfulEntities`](../../doc/models/response-successful-entities.md) | Required | Wrapper for the successful entities, as they are inside a 'data' field in the response. |
| `FailedEntities` | [`ResponseFailedEntities`](../../doc/models/response-failed-entities.md) | Required | Wrapper for the failed entities, as they are inside a 'data' field in the response. |
| `IncompleteEntities` | [`ResponseIncompleteEntities`](../../doc/models/response-incomplete-entities.md) | Required | Wrapper for the incomplete entities, as they are inside a 'data' field in the response. |
| `PostUpgradeFailedEntities` | [`ResponsePostUpgradeFailedEntities`](../../doc/models/response-post-upgrade-failed-entities.md) | Required | Wrapper for the post-upgrade failed entities, as they are inside a 'data' field in the response. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name2",
  "success_count": 114,
  "failure_count": 252,
  "incomplete_count": 124,
  "post_upgrade_failed_count": 16,
  "total_time_in_millis": 176,
  "successful_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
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
  "failed_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  "incomplete_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  "post_upgrade_failed_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

