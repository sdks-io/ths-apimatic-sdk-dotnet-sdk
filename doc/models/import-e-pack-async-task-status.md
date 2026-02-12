
# Import E Pack Async Task Status

*This model accepts additional fields of type object.*

## Structure

`ImportEPackAsyncTaskStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TenantId` | `string` | Optional | GUID of tenant from which the task is initiated. |
| `OrgId` | `int?` | Optional | Organisation ID of the user who initiated the task. |
| `TaskId` | `string` | Optional | Unique identifier for the task. |
| `TaskName` | `string` | Optional | Name of the task. |
| `ImportResponse` | `object` | Optional | Response of imported objects so far. |
| `TaskStatus` | [`TaskStatus?`](../../doc/models/task-status.md) | Optional | Current status of the task. |
| `AuthorId` | `string` | Optional | ID of the user who initiated the task. |
| `ImportPolicy` | [`ImportPolicy?`](../../doc/models/import-policy.md) | Optional | Policy used for the import task. |
| `CreatedAt` | `double?` | Optional | Time when the task was created (in ms since epoch). |
| `InProgressAt` | `double?` | Optional | Time when the task started (in ms since epoch). |
| `CompletedAt` | `double?` | Optional | Time when the task was completed (in ms since epoch). |
| `TotalObjectCount` | `int?` | Optional | Total number of objects to process. |
| `ObjectProcessedCount` | `int?` | Optional | Number of objects processed so far. |
| `ModifiedAt` | `double?` | Optional | Last time the task status was updated (in ms since epoch). |
| `AuthorDisplayName` | `string` | Optional | Display name of the user who initiated the task. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tenant_id": "tenant_id6",
  "org_id": 236,
  "task_id": "task_id2",
  "task_name": "task_name6",
  "import_response": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

