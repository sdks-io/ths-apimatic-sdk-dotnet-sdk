
# Get Async Import Status Response

*This model accepts additional fields of type object.*

## Structure

`GetAsyncImportStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusList` | [`List<ImportEPackAsyncTaskStatus>`](../../doc/models/import-e-pack-async-task-status.md) | Optional | List of task statuses. |
| `LastBatch` | `bool?` | Optional | Indicates whether there are more task statuses to fetch. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status_list": [
    {
      "tenant_id": "tenant_id8",
      "org_id": 4,
      "task_id": "task_id4",
      "task_name": "task_name4",
      "import_response": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "tenant_id": "tenant_id8",
      "org_id": 4,
      "task_id": "task_id4",
      "task_name": "task_name4",
      "import_response": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "last_batch": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

