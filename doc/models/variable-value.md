
# Variable Value

*This model accepts additional fields of type object.*

## Structure

`VariableValue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MValue` | `string` | Optional | The value of the variable |
| `ValueList` | `List<string>` | Optional | The value of the variable if it is a list type |
| `OrgIdentifier` | `string` | Required | The unique name of the org |
| `PrincipalType` | [`PrincipalType1?`](../../doc/models/principal-type-1.md) | Optional | Type of principal to which this value applies. Use USER to assign the value to a specific user, or USER_GROUP to assign it to a group. |
| `PrincipalIdentifier` | `string` | Optional | Unique ID or name of the principal |
| `ModelIdentifier` | `string` | Optional | Unique ID of the model <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `Priority` | `int?` | Optional | The priority assigned to this value. If there are 2 matching values, the one with the higher priority will be picked. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "value": "value2",
  "value_list": [
    "value_list9",
    "value_list0"
  ],
  "org_identifier": "org_identifier2",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier2",
  "model_identifier": "model_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

