
# Sql Query

Response format associated with fetch SQL query api

*This model accepts additional fields of type object.*

## Structure

`SqlQuery`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataId` | `string` | Required | Unique identifier of the metadata. |
| `MetadataName` | `string` | Required | Name of the metadata. |
| `SqlQuery` | `string` | Required | SQL query of a metadata object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id4",
  "metadata_name": "metadata_name4",
  "sql_query": "sql_query0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

