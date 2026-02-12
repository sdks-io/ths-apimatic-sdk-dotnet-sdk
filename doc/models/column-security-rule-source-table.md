
# Column Security Rule Source Table

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRuleSourceTable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | The unique identifier of the source table |
| `Name` | `string` | Required | The name of the source table |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

