
# Validate Communication Channel Request

*This model accepts additional fields of type object.*

## Structure

`ValidateCommunicationChannelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChannelType` | `string` | Required, Constant | Type of communication channel to validate (e.g., WEBHOOK).<br><br>**Value**: `"WEBHOOK"` |
| `ChannelIdentifier` | `string` | Required | Unique identifier or name for the communication channel. |
| `EventType` | `string` | Required, Constant | Event type to validate for this channel.<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "channel_type": "WEBHOOK",
  "channel_identifier": "channel_identifier6",
  "event_type": "LIVEBOARD_SCHEDULE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

