
# Delete Variables Request

*This model accepts additional fields of type object.*

## Structure

`DeleteVariablesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifiers` | `List<string>` | Required | Unique id(s) or name(s) of the variable(s) to delete |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifiers": [
    "identifiers4",
    "identifiers5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

