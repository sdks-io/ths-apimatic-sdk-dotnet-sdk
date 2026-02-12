
# Update Org Request

*This model accepts additional fields of type object.*

## Structure

`UpdateOrgRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the Org |
| `Description` | `string` | Optional | Description of the Org |
| `UserIdentifiers` | `List<string>` | Optional | Add Users to an Org |
| `GroupIdentifiers` | `List<string>` | Optional | Add Default Groups to an Org |
| `Operation` | [`Operation6?`](../../doc/models/operation-6.md) | Optional | Type of update operation. Default operation type is ADD<br><br>**Default**: `Operation6.ADD` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "ADD",
  "name": "name4",
  "description": "description4",
  "user_identifiers": [
    "user_identifiers4",
    "user_identifiers5",
    "user_identifiers6"
  ],
  "group_identifiers": [
    "group_identifiers4",
    "group_identifiers5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

