
# Jwt User Options Full

JWT user options to create a JWT token given the payload.

*Deprecated in 9.12.0.cl. Use user_parameters instead.*

*This model accepts additional fields of type object.*

## Structure

`JwtUserOptionsFull`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Parameters` | [`List<JwtParameter>`](../../doc/models/jwt-parameter.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "parameters": [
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
    },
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
    },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

