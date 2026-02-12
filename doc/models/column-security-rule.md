
# Column Security Rule

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Column` | [`ColumnSecurityRuleColumn`](../../doc/models/column-security-rule-column.md) | Required | - |
| `Groups` | [`List<ColumnSecurityRuleGroup>`](../../doc/models/column-security-rule-group.md) | Optional | Array of groups that have access to this column |
| `SourceTableDetails` | [`ColumnSecurityRuleSourceTable`](../../doc/models/column-security-rule-source-table.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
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
```

