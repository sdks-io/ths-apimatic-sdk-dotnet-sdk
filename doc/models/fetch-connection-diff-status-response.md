
# Fetch Connection Diff Status Response

*This model accepts additional fields of type object.*

## Structure

`FetchConnectionDiffStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `bool?` | Optional | Status of the connection diff. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

