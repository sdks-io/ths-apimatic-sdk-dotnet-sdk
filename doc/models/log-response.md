
# Log Response

*This model accepts additional fields of type object.*

## Structure

`LogResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Date` | `string` | Required | Date timestamp of the log entry |
| `Log` | `string` | Required | Log data |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "date": "date2",
  "log": "log4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

