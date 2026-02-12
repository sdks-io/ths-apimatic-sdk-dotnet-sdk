
# Search Roles Request

*This model accepts additional fields of type object.*

## Structure

`SearchRolesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RoleIdentifiers` | `List<string>` | Optional | unique ID or name of the Roles |
| `OrgIdentifiers` | `List<string>` | Optional | Unique Id or name of the Organisation |
| `GroupIdentifiers` | `List<string>` | Optional | Unique Id or name of the User Group |
| `Privileges` | [`List<Privilege>`](../../doc/models/privilege.md) | Optional | Privileges assigned to the Role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `Deprecated` | `bool?` | Optional | Indicates whether the Role is deprecated. |
| `External` | `bool?` | Optional | Indicates whether the Role is external |
| `SharedViaConnection` | `bool?` | Optional | Indicates whether the Role is shared via connection |
| `Permissions` | [`List<Permission2>`](../../doc/models/permission-2.md) | Optional | Permission details of the Role |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "role_identifiers": [
    "role_identifiers4"
  ],
  "org_identifiers": [
    "org_identifiers7",
    "org_identifiers8",
    "org_identifiers9"
  ],
  "group_identifiers": [
    "group_identifiers2",
    "group_identifiers3",
    "group_identifiers4"
  ],
  "privileges": [
    "PREVIEW_THOUGHTSPOT_SAGE"
  ],
  "deprecated": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

