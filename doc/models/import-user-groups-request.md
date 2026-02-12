
# Import User Groups Request

*This model accepts additional fields of type object.*

## Structure

`ImportUserGroupsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Groups` | [`List<GroupsImportListInput>`](../../doc/models/groups-import-list-input.md) | Optional | Details of groups which are to be imported |
| `DeleteUnspecifiedGroups` | `bool?` | Optional | If set to true, removes groups that are not specified in the API request.<br><br>**Default**: `false` |
| `DryRun` | `bool?` | Optional | If true, the API performs a test operation and returns user IDs whose<br>data will be edited after the import.<br><br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "delete_unspecified_groups": false,
  "dry_run": true,
  "groups": [
    {
      "display_name": "display_name6",
      "group_identifier": "group_identifier4",
      "default_liveboard_identifiers": [
        "default_liveboard_identifiers7",
        "default_liveboard_identifiers8"
      ],
      "description": "description6",
      "privileges": [
        "CAN_CREATE_CATALOG",
        "SYNCMANAGEMENT"
      ],
      "sub_group_identifiers": [
        "sub_group_identifiers2"
      ],
      "type": "TEAM_GROUP",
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

