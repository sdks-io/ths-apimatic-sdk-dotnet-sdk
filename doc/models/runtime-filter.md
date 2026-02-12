
# Runtime Filter

List of runtime parameters need to set during the session.

*This model accepts additional fields of type object.*

## Structure

`RuntimeFilter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuntimeFilter` | `object` | Optional | Runtime filter parameter type in JWT. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

