
# Runtime Sort

List of runtime parameters need to set during the session.

*This model accepts additional fields of type object.*

## Structure

`RuntimeSort`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuntimeSort` | `object` | Optional | Runtime sort parameter type in JWT. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_sort": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

