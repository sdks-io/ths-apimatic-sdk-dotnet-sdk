
# Update Connection Request

*This model accepts additional fields of type object.*

## Structure

`UpdateConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `Name` | `string` | Optional | Updated name of the connection. |
| `Description` | `string` | Optional | Updated description of the connection. |
| `DataWarehouseConfig` | `object` | Optional | Configuration of the data warehouse in JSON. |
| `Validate` | `bool?` | Optional | Indicates whether to validate the connection details.<br><br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier4",
  "validate": true,
  "name": "name8",
  "description": "description8",
  "data_warehouse_config": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

