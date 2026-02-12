
# Runtime Param Override

List of runtime parameters need to set during the session.

*This model accepts additional fields of type object.*

## Structure

`RuntimeParamOverride`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RuntimeParamOverride` | `object` | Optional | Runtime param override type in JWT. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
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

