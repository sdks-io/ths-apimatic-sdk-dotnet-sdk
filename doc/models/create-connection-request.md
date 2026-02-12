
# Create Connection Request

*This model accepts additional fields of type object.*

## Structure

`CreateConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Unique name for the connection. |
| `Description` | `string` | Optional | Description of the connection. |
| `DataWarehouseType` | [`DataWarehouseType3`](../../doc/models/data-warehouse-type-3.md) | Required | Type of the data warehouse. |
| `DataWarehouseConfig` | `object` | Required | Connection configuration attributes in JSON format. To create a connection with tables, include table attributes. See the documentation above for sample JSON. |
| `Validate` | `bool?` | Optional | Validates the connection metadata if tables are included. If you are creating a connection without tables, specify `false`.<br><br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "data_warehouse_type": "CLICKHOUSE",
  "data_warehouse_config": {
    "key1": "val1",
    "key2": "val2"
  },
  "validate": true,
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

