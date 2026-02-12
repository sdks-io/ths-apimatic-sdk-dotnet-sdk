
# Api Key

With API key auth, you send a key-value pair to the API either in the request headers or query parameters.

*This model accepts additional fields of type object.*

## Structure

`ApiKey`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Key` | `string` | Optional | Enter your key name |
| `MValue` | `string` | Optional | Enter you key value |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key8",
  "value": "value0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

