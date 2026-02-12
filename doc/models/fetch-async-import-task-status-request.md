
# Fetch Async Import Task Status Request

*This model accepts additional fields of type object.*

## Structure

`FetchAsyncImportTaskStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TaskIds` | `List<string>` | Optional | List of task IDs to fetch status for. |
| `TaskStatus` | [`List<TaskStatus1>`](../../doc/models/task-status-1.md) | Optional | List of task statuses to filter on. Valid values: [IN_QUEUE, IN_PROGRESS, COMPLETED, FAILED] |
| `AuthorIdentifier` | `string` | Optional | Author GUID or name of async import tasks to filter on. |
| `RecordOffset` | `int?` | Optional | The offset point, starting from where the task status should be included in the response.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of task statuses that should be included in the response starting from offset position.<br><br>**Default**: `5` |
| `IncludeImportResponse` | `bool?` | Optional | Boolean flag to specify whether to include import response in the task status objects.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 5,
  "include_import_response": false,
  "task_ids": [
    "task_ids8",
    "task_ids9"
  ],
  "task_status": [
    "IN_QUEUE",
    "IN_PROGRESS"
  ],
  "author_identifier": "author_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

