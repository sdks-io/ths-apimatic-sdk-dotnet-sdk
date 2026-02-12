
# Search User Groups Request

*This model accepts additional fields of type object.*

## Structure

`SearchUserGroupsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DefaultLiveboardIdentifiers` | `List<string>` | Optional | GUID of Liveboards that are assigned as default Liveboards to the users in the group. |
| `Description` | `string` | Optional | Description of the group |
| `DisplayName` | `string` | Optional | Display name of the group |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the Group object. |
| `GroupIdentifier` | `string` | Optional | GUID or name of the group |
| `OrgIdentifiers` | `List<string>` | Optional | ID or name of the Org to which the group belongs |
| `Privileges` | [`List<Privilege4>`](../../doc/models/privilege-4.md) | Optional | Privileges assigned to the group. |
| `SubGroupIdentifiers` | `List<string>` | Optional | GUID or name of the sub groups. A subgroup is a group assigned to a parent group. |
| `Type` | [`Type29?`](../../doc/models/type-29.md) | Optional | Group type. |
| `UserIdentifiers` | `List<string>` | Optional | GUID or name of the users assigned to the group. |
| `Visibility` | [`Visibility5?`](../../doc/models/visibility-5.md) | Optional | Visibility of the group. To make a group visible to other users and groups,<br>set the visibility to SHAREABLE. |
| `RoleIdentifiers` | `List<string>` | Optional | Filter groups with a list of Roles assigned to a group |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `SortOptions` | [`SortOptions`](../../doc/models/sort-options.md) | Optional | Sort options to filter group details. |
| `IncludeUsers` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.10.0.cl or later</span></div><br>Define Parameter to consider if the users should be included in group search response.<br>**Default**: `true` |
| `IncludeSubGroups` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.10.0.cl or later</span></div><br>Define Parameter to consider if the sub groups should be included in group search response.<br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "include_users": true,
  "include_sub_groups": true,
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers7",
    "default_liveboard_identifiers8",
    "default_liveboard_identifiers9"
  ],
  "description": "description6",
  "display_name": "display_name6",
  "name_pattern": "name_pattern0",
  "group_identifier": "group_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

