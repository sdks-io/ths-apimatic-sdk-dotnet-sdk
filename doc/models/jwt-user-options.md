
# Jwt User Options

JWT user options to create a JWT token given the payload.

*Deprecated in 9.12.0.cl. Use user_parameters instead.*

*This model accepts additional fields of type object.*

## Structure

`JwtUserOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Parameters` | [`List<JwtUserOptionsParameters>`](../../doc/models/containers/jwt-user-options-parameters.md) | Optional | This is List of a container for any-of cases. |
| `Metadata` | [`List<JwtMetadataObject>`](../../doc/models/jwt-metadata-object.md) | Optional | - |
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
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LOGICAL_TABLE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LOGICAL_TABLE",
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

