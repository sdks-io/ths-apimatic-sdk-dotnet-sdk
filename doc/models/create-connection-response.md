
# Create Connection Response

*This model accepts additional fields of type object.*

## Structure

`CreateConnectionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | ID of the connection created. |
| `Name` | `string` | Required | Name of the connection. |
| `DataWarehouseType` | [`DataWarehouseType`](../../doc/models/data-warehouse-type.md) | Required | Type of data warehouse. |
| `Details` | `object` | Optional | Details of the connection. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "data_warehouse_type": "GOOGLE_SHEETS",
  "details": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

