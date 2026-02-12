
# Single Answer Request

*This model accepts additional fields of type object.*

## Structure

`SingleAnswerRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Query` | `string` | Required | A natural language query string to generate the Answer. |
| `MetadataIdentifier` | `string` | Required | ID of the metadata object, such as a Worksheet or Model, to use as a data source for the query. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query0",
  "metadata_identifier": "metadata_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

