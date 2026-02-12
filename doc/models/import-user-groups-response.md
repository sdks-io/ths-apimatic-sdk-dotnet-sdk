
# Import User Groups Response

*This model accepts additional fields of type object.*

## Structure

`ImportUserGroupsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GroupsAdded` | [`List<UserGroup>`](../../doc/models/user-group.md) | Required | The groups which are added into the system. |
| `GroupsDeleted` | [`List<UserGroup>`](../../doc/models/user-group.md) | Required | The groups which are deleted from the system. |
| `GroupsUpdated` | [`List<UserGroup>`](../../doc/models/user-group.md) | Required | The groups which are updated in the system. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "groups_added": [
    {
      "id": "id4",
      "name": "name4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "groups_deleted": [
    {
      "id": "id0",
      "name": "name0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "groups_updated": [
    {
      "id": "id6",
      "name": "name6",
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
```

