
# Calendar Response

*This model accepts additional fields of type object.*

## Structure

`CalendarResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CalendarName` | `string` | Optional | Name of the calendar |
| `ConnectionName` | `string` | Optional | Name of the connection |
| `DataWarehouseType` | `string` | Optional | Type of data warehouse |
| `ModificationTimeInMillis` | `string` | Optional | Last modification time in milliseconds |
| `AuthorName` | `string` | Optional | Name of the author who created the calendar |
| `ConnectionId` | `string` | Optional | Unique ID of the connection |
| `CalendarId` | `string` | Optional | Unique ID of the calendar |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "calendar_name": "calendar_name2",
  "connection_name": "connection_name4",
  "data_warehouse_type": "data_warehouse_type2",
  "modification_time_in_millis": "modification_time_in_millis4",
  "author_name": "author_name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

