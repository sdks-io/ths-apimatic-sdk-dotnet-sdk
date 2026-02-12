
# Search Connection Request

*This model accepts additional fields of type object.*

## Structure

`SearchConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Connections` | [`List<ConnectionInput>`](../../doc/models/connection-input.md) | Optional | List of connections and name pattern |
| `DataWarehouseTypes` | [`List<DataWarehouseType1>`](../../doc/models/data-warehouse-type-1.md) | Optional | Array of types of data warehouse defined for the connection. |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `TagIdentifiers` | `List<string>` | Optional | Unique ID or name of tags. |
| `DataWarehouseObjectType` | [`DataWarehouseObjectType?`](../../doc/models/data-warehouse-object-type.md) | Optional | Data warehouse object type. |
| `SortOptions` | [`SortOptionInput`](../../doc/models/sort-option-input.md) | Optional | Sort options. |
| `IncludeDetails` | `bool?` | Optional | Indicates whether to include complete details of the connection objects. |
| `Configuration` | `object` | Optional | Configuration values. If empty we are fetching configuration from datasource based on given connection id. If required you can provide config details to fetch specific details. Example input: {}, {"warehouse":"SMALL_WH","database":"DEVELOPMENT"}. This is only applicable when data_warehouse_object_type is selected. |
| `AuthenticationType` | [`AuthenticationType2?`](../../doc/models/authentication-type-2.md) | Optional | List of authentication types to fetch data_ware_house_objects from external Data warehouse. This is only applicable when data_warehouse_object_type is selected.<br><br>**Default**: `AuthenticationType2.SERVICE_ACCOUNT` |
| `ShowResolvedParameters` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.9.0.cl or later</span></div><br>Indicates whether to show resolved parameterised values.<br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "authentication_type": "SERVICE_ACCOUNT",
  "show_resolved_parameters": false,
  "connections": [
    {
      "identifier": "identifier6",
      "name_pattern": "name_pattern0",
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
    },
    {
      "identifier": "identifier6",
      "name_pattern": "name_pattern0",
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
  ],
  "data_warehouse_types": [
    "DREMIO",
    "TRINO"
  ],
  "tag_identifiers": [
    "tag_identifiers0",
    "tag_identifiers9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

