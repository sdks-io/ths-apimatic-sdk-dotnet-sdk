
# Data Warehouse Object Input

*This model accepts additional fields of type object.*

## Structure

`DataWarehouseObjectInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Database` | `string` | Optional | Name of the database. |
| `Schema` | `string` | Optional | Name of the schema within the database. |
| `Table` | `string` | Optional | Name of the table within the schema. |
| `Column` | `string` | Optional | Name of the column within the table. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "database": "database6",
  "schema": "schema8",
  "table": "table4",
  "column": "column2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

