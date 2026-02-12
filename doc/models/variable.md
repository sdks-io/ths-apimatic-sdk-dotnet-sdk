
# Variable

Variable object

*This model accepts additional fields of type object.*

## Structure

`Variable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier of the variable |
| `Name` | `string` | Required | Name of the variable |
| `VariableType` | [`VariableType?`](../../doc/models/variable-type.md) | Optional | Type of the variable |
| `Sensitive` | `bool?` | Optional | If the variable is sensitive |
| `Values` | [`List<VariableValue>`](../../doc/models/variable-value.md) | Optional | Values of the variable |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "variable_type": "CONNECTION_PROPERTY_PER_PRINCIPAL",
  "sensitive": false,
  "values": [
    {
      "value": "value2",
      "value_list": [
        "value_list1",
        "value_list0",
        "value_list9"
      ],
      "org_identifier": "org_identifier8",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier2",
      "model_identifier": "model_identifier8",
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

