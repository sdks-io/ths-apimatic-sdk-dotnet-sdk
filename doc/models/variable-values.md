
# Variable Values

Variable values.

*This model accepts additional fields of type object.*

## Structure

`VariableValues`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | The name of the existing formula variable. |
| `Values` | [`List<VariableValuesValues>`](../../doc/models/containers/variable-values-values.md) | Required | This is List of a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "values": [
    "String7",
    "String8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

