
# Dbt Search Response

*This model accepts additional fields of type object.*

## Structure

`DbtSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DbtConnectionIdentifier` | `string` | Optional | - |
| `ProjectName` | `string` | Optional | - |
| `ConnectionId` | `string` | Optional | - |
| `ConnectionName` | `string` | Optional | - |
| `CdwDatabase` | `string` | Optional | - |
| `ImportType` | `string` | Optional | - |
| `AuthorName` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dbt_connection_identifier": "dbt_connection_identifier2",
  "project_name": "project_name4",
  "connection_id": "connection_id6",
  "connection_name": "connection_name2",
  "cdw_database": "cdw_database8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

