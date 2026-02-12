
# External Table Input

*This model accepts additional fields of type object.*

## Structure

`ExternalTableInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `DatabaseName` | `string` | Optional | Name of the database. |
| `SchemaName` | `string` | Optional | Name of the schema. |
| `TableName` | `string` | Required | Name of the table. Table names may be case-sensitive depending on the database system. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier6",
  "database_name": "database_name2",
  "schema_name": "schema_name0",
  "table_name": "table_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

