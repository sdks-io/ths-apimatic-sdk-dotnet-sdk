
# Jwt Parameter

List of runtime parameters need to set during the session.

*This model accepts additional fields of type object.*

## Structure

`JwtParameter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuntimeFilter` | `object` | Optional | Runtime filter parameter type in JWT. |
| `RuntimeSort` | `object` | Optional | Runtime sort parameter type in JWT. |
| `RuntimeParamOverride` | `object` | Optional | Runtime param override type in JWT. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "runtime_sort": {
    "key1": "val1",
    "key2": "val2"
  },
  "runtime_param_override": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

