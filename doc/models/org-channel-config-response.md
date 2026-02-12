
# Org Channel Config Response

*This model accepts additional fields of type object.*

## Structure

`OrgChannelConfigResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Org` | [`OrgDetails`](../../doc/models/org-details.md) | Required | - |
| `Preferences` | [`List<EventChannelConfig>`](../../doc/models/event-channel-config.md) | Required | Event-specific communication channel configurations for this org |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org": {
    "id": "id6",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "preferences": [
    {
      "event_type": "LIVEBOARD_SCHEDULE",
      "channels": [
        "WEBHOOK",
        "EMAIL",
        "WEBHOOK"
      ],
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

