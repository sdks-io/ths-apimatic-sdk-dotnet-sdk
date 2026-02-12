
# Column

*This model accepts additional fields of type object.*

## Structure

`Column`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the column |
| `DataType` | `string` | Required | Data type of the column |
| `IsAggregate` | `string` | Optional | Determines if the column schema is an aggregate |
| `CanImport` | `bool?` | Optional | Determines if the column schema can be imported |
| `Selected` | `bool?` | Optional | Determines if the table is selected |
| `IsLinkedActive` | `bool?` | Optional | Determines if the table is linked |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "data_type": "data_type4",
  "is_aggregate": "is_aggregate4",
  "can_import": false,
  "selected": false,
  "is_linked_active": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

