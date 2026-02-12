
# Update User Group Request

*This model accepts additional fields of type object.*

## Structure

`UpdateUserGroupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the group to modify. |
| `DefaultLiveboardIdentifiers` | `List<string>` | Optional | ID of the Liveboards to be assigned as default Liveboards to the users in the group. |
| `Description` | `string` | Optional | Description for the group. |
| `DisplayName` | `string` | Optional | Display name of the group. |
| `Privileges` | [`List<Privilege1>`](../../doc/models/privilege-1.md) | Optional | Privileges to assign to the group. |
| `SubGroupIdentifiers` | `List<string>` | Optional | GUID or name of the sub groups. A subgroup is a group assigned to a parent group. |
| `Type` | [`Type31?`](../../doc/models/type-31.md) | Optional | Type of the group |
| `UserIdentifiers` | `List<string>` | Optional | GUID or name of the users to assign to the group. |
| `Visibility` | [`Visibility7?`](../../doc/models/visibility-7.md) | Optional | Visibility of the group. To make a group visible to other users and<br>groups, set the visibility to SHAREABLE. |
| `RoleIdentifiers` | `List<string>` | Optional | Role identifiers of the Roles that should be assigned to the group. |
| `Operation` | [`Operation5?`](../../doc/models/operation-5.md) | Optional | Type of update operation. Default operation type is REPLACE<br><br>**Default**: `Operation5.REPLACE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name8",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers5",
    "default_liveboard_identifiers6",
    "default_liveboard_identifiers7"
  ],
  "description": "description2",
  "display_name": "display_name8",
  "privileges": [
    "LIVEBOARD_VERIFIER",
    "PREVIEW_THOUGHTSPOT_SAGE",
    "CAN_MANAGE_VERSION_CONTROL"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

