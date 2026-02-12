
# Variable Put Assignment Input

Input for variable value put operations

*This model accepts additional fields of type object.*

## Structure

`VariablePutAssignmentInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AssignedValues` | `List<string>` | Required | Values of the variable |
| `OrgIdentifier` | `string` | Optional | The unique name of the org |
| `PrincipalType` | [`PrincipalType3?`](../../doc/models/principal-type-3.md) | Optional | Principal type |
| `PrincipalIdentifier` | `string` | Optional | Unique ID or name of the principal |
| `ModelIdentifier` | `string` | Optional | Unique ID of the model |
| `Priority` | `int?` | Optional | Priority level |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "assigned_values": [
    "assigned_values3",
    "assigned_values4",
    "assigned_values5"
  ],
  "org_identifier": "org_identifier8",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier4",
  "model_identifier": "model_identifier2",
  "priority": 208,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

