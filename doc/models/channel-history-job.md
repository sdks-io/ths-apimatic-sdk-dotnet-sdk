
# Channel History Job

A single job execution record for a channel.

*This model accepts additional fields of type object.*

## Structure

`ChannelHistoryJob`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for this job. |
| `Status` | [`Status1`](../../doc/models/status-1.md) | Required | Delivery status of this job. |
| `CreationTimeInMillis` | `object` | Required | Timestamp when this job was created (epoch milliseconds). |
| `Detail` | `string` | Optional | Additional delivery details such as HTTP response code or error message. |
| `TryCount` | `int?` | Optional | Number of attempts made. 1 indicates first attempt. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "status": "PENDING",
  "creation_time_in_millis": {
    "key1": "val1",
    "key2": "val2"
  },
  "detail": "detail8",
  "try_count": 46,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

