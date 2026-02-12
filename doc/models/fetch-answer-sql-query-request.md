
# Fetch Answer Sql Query Request

*This model accepts additional fields of type object.*

## Structure

`FetchAnswerSqlQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataIdentifier` | `string` | Required | ID or name of an Answer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

