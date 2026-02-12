
# Callback Input

CALLBACK Custom Action Type

*This model accepts additional fields of type object.*

## Structure

`CallbackInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reference` | `string` | Optional | Reference name. By default, the value will be set to action name. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "reference": "reference4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

