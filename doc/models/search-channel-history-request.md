
# Search Channel History Request

*This model accepts additional fields of type object.*

## Structure

`SearchChannelHistoryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChannelType` | `string` | Required, Constant | Type of communication channel to search history for.<br><br>**Value**: `"WEBHOOK"` |
| `JobIds` | `List<string>` | Optional | List of job execution record IDs to retrieve. |
| `ChannelIdentifiers` | `List<string>` | Optional | List of channel IDs or names to filter by. |
| `ChannelStatus` | [`ChannelStatus?`](../../doc/models/channel-status.md) | Optional | Filter by channel delivery status. |
| `Events` | [`List<ChannelHistoryEventInput>`](../../doc/models/channel-history-event-input.md) | Optional | Filter by events that triggered the channel. |
| `StartEpochTimeInMillis` | `object` | Optional | Filter records created on or after this time (epoch milliseconds). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "channel_type": "WEBHOOK",
  "job_ids": [
    "job_ids1",
    "job_ids2",
    "job_ids3"
  ],
  "channel_identifiers": [
    "channel_identifiers5",
    "channel_identifiers6"
  ],
  "channel_status": "PENDING",
  "events": [
    {
      "type": "type0",
      "identifier": "identifier8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "start_epoch_time_in_millis": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

