
# Column Security Rule Group Operation

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRuleGroupOperation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Operation` | [`Operation1`](../../doc/models/operation-1.md) | Required | Type of operation to be performed on the groups |
| `GroupIdentifiers` | `List<string>` | Required | Array of group identifiers (name or GUID) on which the operation will be performed |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "group_identifiers": [
    "group_identifiers2"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

