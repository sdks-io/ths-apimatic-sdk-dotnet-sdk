
# Value Scope Input

Input for filtering variable values by scope in search operations

*This model accepts additional fields of type object.*

## Structure

`ValueScopeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifier` | `string` | Optional | The unique name of the org |
| `PrincipalType` | [`PrincipalType?`](../../doc/models/principal-type.md) | Optional | Type of principal to filter by. Use USER to filter values assigned to specific users, or USER_GROUP to filter values assigned to groups. |
| `PrincipalIdentifier` | `string` | Optional | Unique ID or name of the principal |
| `ModelIdentifier` | `string` | Optional | Unique ID or name of the model to filter by. Applicable only for FORMULA_VARIABLE type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier8",
  "model_identifier": "model_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

