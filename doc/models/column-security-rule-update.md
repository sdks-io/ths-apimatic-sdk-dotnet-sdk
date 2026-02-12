
# Column Security Rule Update

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRuleUpdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ColumnIdentifier` | `string` | Required | Column identifier (col_id or name) |
| `IsUnsecured` | `bool?` | Optional | If true, the column will be marked as unprotected and all groups associated with it will be removed |
| `GroupAccess` | [`List<ColumnSecurityRuleGroupOperation>`](../../doc/models/column-security-rule-group-operation.md) | Optional | Array of group operation objects that specifies the actions for groups to be associated with a column |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "column_identifier": "column_identifier8",
  "is_unsecured": false,
  "group_access": [
    {
      "operation": "REPLACE",
      "group_identifiers": [
        "group_identifiers0"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "operation": "REPLACE",
      "group_identifiers": [
        "group_identifiers0"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "operation": "REPLACE",
      "group_identifiers": [
        "group_identifiers0"
      ],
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

