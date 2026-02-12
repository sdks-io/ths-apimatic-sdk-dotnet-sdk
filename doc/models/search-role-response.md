
# Search Role Response

Response for search role api should handle hidden privileges as well.

*This model accepts additional fields of type object.*

## Structure

`SearchRoleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique Id of the role. |
| `Name` | `string` | Required | Name of the role |
| `Description` | `string` | Required | Description of the role |
| `GroupsAssignedCount` | `int?` | Optional | number of groups assigned with this role |
| `Orgs` | [`List<GenericInfo>`](../../doc/models/generic-info.md) | Optional | Orgs in which role exists. |
| `Groups` | [`List<GenericInfo>`](../../doc/models/generic-info.md) | Optional | Details of groups assigned with this role |
| `Privileges` | [`List<Privilege>`](../../doc/models/privilege.md) | Required | Privileges granted to the role. |
| `Permission` | [`Permission?`](../../doc/models/permission.md) | Optional | Permission details of the Role |
| `AuthorId` | `string` | Optional | Unique identifier of author of the role. |
| `ModifierId` | `string` | Optional | Unique identifier of modifier of the role. |
| `CreationTimeInMillis` | `object` | Optional | Creation time of the role in milliseconds. |
| `ModificationTimeInMillis` | `object` | Optional | Last modified time of the role in milliseconds. |
| `Deleted` | `bool?` | Optional | Indicates whether the role is deleted. |
| `Deprecated` | `bool?` | Optional | Indicates whether the role is deprecated. |
| `External` | `bool?` | Optional | Indicates whether the role is external. |
| `Hidden` | `bool?` | Optional | Indicates whether the role is hidden. |
| `SharedViaConnection` | `bool?` | Optional | Indicates whether the role is shared via connection |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "description": "description4",
  "groups_assigned_count": 14,
  "orgs": [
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
  "privileges": [
    "RANALYSIS",
    "BYPASSRLS"
  ],
  "permission": "MODIFY",
  "author_id": "author_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

