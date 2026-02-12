
# Search Calendars Request

*This model accepts additional fields of type object.*

## Structure

`SearchCalendarsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Optional | Unique ID or name of the connection. |
| `NamePattern` | `string` | Optional | Pattern to match for calendar names (use '%' for wildcard match). |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `SortOptions` | [`SortOption`](../../doc/models/sort-option.md) | Optional | Sort options. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "connection_identifier": "connection_identifier0",
  "name_pattern": "name_pattern8",
  "sort_options": {
    "field_name": "DEFAULT",
    "order": "ASC",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

