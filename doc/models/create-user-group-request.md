
# Create User Group Request

*This model accepts additional fields of type object.*

## Structure

`CreateUserGroupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the group. The group name must be unique. |
| `DisplayName` | `string` | Required | Display name for the group. |
| `DefaultLiveboardIdentifiers` | `List<string>` | Optional | GUID of the Liveboards to assign as default Liveboards to the users in the group. |
| `Description` | `string` | Optional | Description of the group |
| `Privileges` | [`List<Privilege1>`](../../doc/models/privilege-1.md) | Optional | Privileges to assign to the group |
| `SubGroupIdentifiers` | `List<string>` | Optional | GUID or name of the sub groups. A subgroup is a group assigned to a parent group. |
| `Type` | [`Type29?`](../../doc/models/type-29.md) | Optional | Group type.<br><br>**Default**: `Type29.LOCAL_GROUP` |
| `UserIdentifiers` | `List<string>` | Optional | GUID or name of the users to assign to the group. |
| `Visibility` | [`Visibility5?`](../../doc/models/visibility-5.md) | Optional | Visibility of the group. To make a group visible to other users and groups,<br>set the visibility to SHAREABLE.<br><br>**Default**: `Visibility5.SHARABLE` |
| `RoleIdentifiers` | `List<string>` | Optional | Role identifiers of the roles that should be assigned to the group. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "display_name": "display_name0",
  "type": "LOCAL_GROUP",
  "visibility": "SHARABLE",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers3",
    "default_liveboard_identifiers4",
    "default_liveboard_identifiers5"
  ],
  "description": "description0",
  "privileges": [
    "ADMINISTRATION",
    "AUTHORING",
    "USERDATAUPLOADING"
  ],
  "sub_group_identifiers": [
    "sub_group_identifiers6"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

