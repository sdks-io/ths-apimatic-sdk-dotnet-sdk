
# Response Schedule Run

Schedule run response object

*This model accepts additional fields of type object.*

## Structure

`ResponseScheduleRun`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | GUID of the scheduled job. |
| `StartTimeInMillis` | `int` | Required | Schedule run start time in milliseconds. |
| `EndTimeInMillis` | `int` | Required | Schedule run end time in milliseconds. |
| `Status` | `string` | Required | Status of the schedule run. |
| `Detail` | `string` | Optional | Message details related to the schedule run. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "start_time_in_millis": 250,
  "end_time_in_millis": 64,
  "status": "status0",
  "detail": "detail4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

