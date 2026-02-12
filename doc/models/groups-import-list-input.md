
# Groups Import List Input

*This model accepts additional fields of type object.*

## Structure

`GroupsImportListInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DisplayName` | `string` | Required | Unique display name of the group. |
| `GroupIdentifier` | `string` | Required | Unique ID or name of the group. |
| `DefaultLiveboardIdentifiers` | `List<string>` | Optional | Unique ID of Liveboards that will be assigned as default Liveboards to the users in the group. |
| `Description` | `string` | Optional | Description of the group. |
| `Privileges` | [`List<Privilege1>`](../../doc/models/privilege-1.md) | Optional | Privileges that will be assigned to the group. |
| `SubGroupIdentifiers` | `List<string>` | Optional | Unique ID or name of the sub-groups to add to the group. |
| `Type` | [`Type2?`](../../doc/models/type-2.md) | Optional | Type of the group. |
| `UserIdentifiers` | `List<string>` | Optional | Unique ID or name of the users to assign to the group. |
| `Visibility` | [`Visibility2?`](../../doc/models/visibility-2.md) | Optional | Visibility of the group. The SHARABLE makes a group visible to other users and groups, and thus allows them to share objects. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "display_name": "display_name0",
  "group_identifier": "group_identifier8",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers1",
    "default_liveboard_identifiers2",
    "default_liveboard_identifiers3"
  ],
  "description": "description0",
  "privileges": [
    "SHAREWITHALL",
    "DATAMANAGEMENT",
    "USERMANAGEMENT"
  ],
  "sub_group_identifiers": [
    "sub_group_identifiers6",
    "sub_group_identifiers7"
  ],
  "type": "TEAM_GROUP",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

