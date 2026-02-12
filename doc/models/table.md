
# Table

*This model accepts additional fields of type object.*

## Structure

`Table`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the table. |
| `Columns` | [`List<Column>`](../../doc/models/column.md) | Optional | Columns of the table. |
| `Type` | `string` | Optional | Type of table. Either view or table |
| `Description` | `string` | Optional | Description of the table |
| `Selected` | `bool?` | Optional | Determines if the table is selected |
| `Linked` | `bool?` | Optional | Determines if the table is linked |
| `Relationships` | `object` | Optional | List of relationships for the table |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "columns": [
    {
      "name": "name0",
      "data_type": "data_type8",
      "is_aggregate": "is_aggregate8",
      "can_import": false,
      "selected": false,
      "is_linked_active": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type": "type2",
  "description": "description8",
  "selected": false,
  "linked": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

