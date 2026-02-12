
# Fetch Liveboard Sql Query Request

*This model accepts additional fields of type object.*

## Structure

`FetchLiveboardSqlQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | ID or name of the Liveboard. |
| `VisualizationIdentifiers` | `List<string>` | Optional | Unique ID or name of visualizations. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier8",
  "visualization_identifiers": [
    "visualization_identifiers8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

