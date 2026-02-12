
# Org Preference Search Criteria Input

*This model accepts additional fields of type object.*

## Structure

`OrgPreferenceSearchCriteriaInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifier` | `string` | Required | Unique identifier or name of the org |
| `EventTypes` | [`List<EventType>`](../../doc/models/event-type.md) | Optional | Event types to search for. If not provided, all event types for this org are returned. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "event_types": [
    "LIVEBOARD_SCHEDULE"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

