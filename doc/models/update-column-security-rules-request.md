
# Update Column Security Rules Request

*This model accepts additional fields of type object.*

## Structure

`UpdateColumnSecurityRulesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | GUID or name of the table for which we want to create column security rules |
| `ObjIdentifier` | `string` | Optional | The object ID of the table |
| `ClearCsr` | `bool?` | Optional | If true, then all the secured columns will be marked as unprotected, and all the group associations will be removed |
| `ColumnSecurityRules` | [`List<ColumnSecurityRuleUpdate>`](../../doc/models/column-security-rule-update.md) | Required | Array where each object defines the security rule for a specific column |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "column_security_rules": [
    {
      "column_identifier": "column_identifier6",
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
  ],
  "identifier": "identifier6",
  "obj_identifier": "obj_identifier0",
  "clear_csr": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

