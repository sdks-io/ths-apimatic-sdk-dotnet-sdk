
# Sql Query Response

*This model accepts additional fields of type object.*

## Structure

`SqlQueryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataId` | `string` | Required | Unique identifier of the metadata. |
| `MetadataName` | `string` | Required | Name of the metadata. |
| `MetadataType` | [`MetadataType1`](../../doc/models/metadata-type-1.md) | Required | Type of the metadata. |
| `SqlQueries` | [`List<SqlQuery>`](../../doc/models/sql-query.md) | Required | SQL query details of metadata objects. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id2",
  "metadata_name": "metadata_name2",
  "metadata_type": "ANSWER",
  "sql_queries": [
    {
      "metadata_id": "metadata_id2",
      "metadata_name": "metadata_name2",
      "sql_query": "sql_query2",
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

