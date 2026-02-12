
# Connection Input

*This model accepts additional fields of type object.*

## Structure

`ConnectionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Unique ID or name of the connection. |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the connection object. User `%` for a wildcard match. |
| `DataWarehouseObjects` | [`List<DataWarehouseObjectInput>`](../../doc/models/data-warehouse-object-input.md) | Optional | Filter options for databases, schemas, tables and columns. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier0",
  "name_pattern": "name_pattern6",
  "data_warehouse_objects": [
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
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

