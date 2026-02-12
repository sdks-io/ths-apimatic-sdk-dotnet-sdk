
# Schedule History Runs Options Input

*This model accepts additional fields of type object.*

## Structure

`ScheduleHistoryRunsOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IncludeHistoryRuns` | `bool?` | Optional | Indicates whether to fetch history runs for the scheduled notification.<br><br>**Default**: `false` |
| `RecordSize` | `int?` | Optional | Indicates the max number of records that can be fetched as past runs of any scheduled job.<br><br>**Default**: `10` |
| `RecordOffset` | `int?` | Optional | Indicates the starting record number from where history runs records should be fetched.<br><br>**Default**: `0` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "include_history_runs": false,
  "record_size": 10,
  "record_offset": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

