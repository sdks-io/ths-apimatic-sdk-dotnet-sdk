
# Put Variable Values Request

*This model accepts additional fields of type object.*

## Structure

`PutVariableValuesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Operation` | [`Operation2?`](../../doc/models/operation-2.md) | Optional | Operation to perform |
| `VariableAssignment` | [`List<VariablePutAssignmentInput>`](../../doc/models/variable-put-assignment-input.md) | Required | Variable assignments |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "variable_assignment": [
    {
      "assigned_values": [
        "assigned_values1",
        "assigned_values0",
        "assigned_values9"
      ],
      "org_identifier": "org_identifier4",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier0",
      "model_identifier": "model_identifier6",
      "priority": 226,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "operation": "ADD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

