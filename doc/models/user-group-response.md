
# User Group Response

*This model accepts additional fields of type object.*

## Structure

`UserGroupResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorId` | `string` | Optional | The unique identifier of the object |
| `CompleteDetail` | `bool?` | Optional | Indicates whether the response has complete detail of the group. |
| `Content` | `object` | Optional | Content details of the group |
| `CreationTimeInMillis` | `double?` | Optional | Creation time of the group in milliseconds |
| `DefaultLiveboards` | [`List<UserGroup>`](../../doc/models/user-group.md) | Optional | Liveboards that are assigned as default Liveboards to the group. |
| `Deleted` | `bool?` | Optional | Indicates whether the group is deleted |
| `Deprecated` | `bool?` | Optional | Indicates whether the group is deprecated |
| `Description` | `string` | Optional | Description of the group |
| `DisplayName` | `string` | Required | Display name of the group. |
| `External` | `bool?` | Optional | Indicates whether the group is external |
| `GenerationNumber` | `int?` | Optional | Generation number of the group |
| `Hidden` | `bool?` | Optional | Indicates whether the group is hidden |
| `Id` | `string` | Required | The unique identifier of the object |
| `Index` | `int?` | Optional | Index number of the group |
| `IndexVersion` | `int?` | Optional | Index version number of the group |
| `MetadataVersion` | `int?` | Optional | Metadata version number of the group |
| `ModificationTimeInMillis` | `double?` | Optional | Last modified time of the group in milliseconds. |
| `ModifierId` | `string` | Optional | The unique identifier of the object |
| `Name` | `string` | Required | Name of the group. |
| `Orgs` | [`List<UserGroup>`](../../doc/models/user-group.md) | Optional | Orgs in which group exists. |
| `OwnerId` | `string` | Optional | The unique identifier of the object |
| `ParentType` | [`ParentType1?`](../../doc/models/parent-type-1.md) | Optional | Parent type of the group. |
| `Privileges` | `List<string>` | Optional | Privileges which are assigned to the group |
| `SubGroups` | [`List<UserGroup>`](../../doc/models/user-group.md) | Optional | Groups who are part of the group |
| `SystemGroup` | `bool?` | Optional | Indicates whether the group is a system group. |
| `Tags` | [`List<UserGroup>`](../../doc/models/user-group.md) | Optional | Tags associated with the group. |
| `Type` | [`Type2?`](../../doc/models/type-2.md) | Optional | Type of the group. |
| `Users` | [`List<UserGroup>`](../../doc/models/user-group.md) | Optional | Users who are part of the group. |
| `Visibility` | [`Visibility2`](../../doc/models/visibility-2.md) | Required | Visibility of the group. The SHARABLE makes a group visible to other users and groups, and thus allows them to share objects. |
| `Roles` | [`List<Role>`](../../doc/models/role.md) | Optional | List of roles assgined to the user |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "author_id": "author_id2",
  "complete_detail": false,
  "content": {
    "key1": "val1",
    "key2": "val2"
  },
  "creation_time_in_millis": 141.52,
  "default_liveboards": [
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "display_name": "display_name2",
  "id": "id2",
  "name": "name2",
  "visibility": "SHARABLE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

