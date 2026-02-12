
# Column Security Rule Response

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRuleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TableGuid` | `string` | Optional | GUID of the table for which the column security rules are fetched |
| `ObjId` | `string` | Optional | Object ID of the table for which the column security rules are fetched |
| `ColumnSecurityRules` | [`List<ColumnSecurityRule>`](../../doc/models/column-security-rule.md) | Optional | Array containing column security rule objects |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "table_guid": "table_guid6",
  "obj_id": "obj_id6",
  "column_security_rules": [
    {
      "column": {
        "id": "id4",
        "name": "name4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "groups": [
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "source_table_details": {
        "id": "id2",
        "name": "name2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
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

