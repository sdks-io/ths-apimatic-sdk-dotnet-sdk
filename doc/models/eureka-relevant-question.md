
# Eureka Relevant Question

*This model accepts additional fields of type object.*

## Structure

`EurekaRelevantQuestion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Query` | `string` | Optional | NL query that can be run using spotter aka natural language search to get an AI generated answer. |
| `DataSourceIdentifier` | `string` | Optional | Unique identifier of the data source on which this query can be run on. |
| `DataSourceName` | `string` | Optional | Display name of the data source on which this query can be run on. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "data_source_identifier": "data_source_identifier4",
  "data_source_name": "data_source_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

