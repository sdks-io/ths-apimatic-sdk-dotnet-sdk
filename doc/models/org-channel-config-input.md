
# Org Channel Config Input

*This model accepts additional fields of type object.*

## Structure

`OrgChannelConfigInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifier` | `string` | Required | Unique identifier or name of the org |
| `Operation` | [`Operation?`](../../doc/models/operation.md) | Optional | Operation to perform. REPLACE: Update preferences (default). RESET: Remove org-specific configurations, causing fallback to cluster-level preferences.<br><br>**Default**: `Operation.REPLACE` |
| `Preferences` | [`List<EventChannelConfigInput>`](../../doc/models/event-channel-config-input.md) | Optional | Event-specific configurations. Required for REPLACE operation. |
| `ResetEvents` | [`List<ResetEvent>`](../../doc/models/reset-event.md) | Optional | Event types to reset. Required for RESET operation. Org-specific configurations for these events will be removed, causing fallback to cluster-level preferences. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier2",
  "operation": "REPLACE",
  "preferences": [
    {
      "event_type": "event_type2",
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
  "reset_events": [
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

