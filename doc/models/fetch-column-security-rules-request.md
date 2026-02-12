
# Fetch Column Security Rules Request

*This model accepts additional fields of type object.*

## Structure

`FetchColumnSecurityRulesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tables` | [`List<ColumnSecurityRuleTableInput>`](../../doc/models/column-security-rule-table-input.md) | Required | Array of table identifier objects for which to fetch column security rules |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tables": [
    {
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier2",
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

