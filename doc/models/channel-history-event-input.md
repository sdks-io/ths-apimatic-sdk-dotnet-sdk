
# Channel History Event Input

Event specification for channel history search.

*This model accepts additional fields of type object.*

## Structure

`ChannelHistoryEventInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required, Constant | Type of the event.<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `Identifier` | `string` | Optional | Unique ID or name of the event. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LIVEBOARD_SCHEDULE",
  "identifier": "identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

