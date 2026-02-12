
# System Info

*This model accepts additional fields of type object.*

## Structure

`SystemInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The unique identifier of the object |
| `Name` | `string` | Optional | Name of the cluster. |
| `ReleaseVersion` | `string` | Optional | The release version of the cluster. |
| `TimeZone` | `string` | Optional | The timezone of the cluster. |
| `Locale` | `string` | Optional | The default locale of the cluster. |
| `DateFormat` | `string` | Optional | The default date format representation of the cluster. |
| `ApiVersion` | `string` | Optional | The API version of the cluster. |
| `Type` | `string` | Optional | The deployment type of the cluster. |
| `Environment` | `string` | Optional | The deployed environment of the cluster. |
| `License` | `string` | Optional | The license applied to the cluster. |
| `DateTimeFormat` | `string` | Optional | The default date time format representation of the cluster. |
| `TimeFormat` | `string` | Optional | The default time format representation of the cluster. |
| `SystemUserId` | `string` | Optional | The unique identifier of system user. |
| `SuperUserId` | `string` | Optional | The unique identifier of super user. |
| `HiddenObjectId` | `string` | Optional | The unique identifier of hidden object. |
| `SystemGroupId` | `string` | Optional | The unique identifier of system group. |
| `TsadminUserId` | `string` | Optional | The unique identifier of tsadmin user. |
| `AdminGroupId` | `string` | Optional | The unique identifier of admin group. |
| `AllTablesConnectionId` | `string` | Optional | The unique identifier of all tables connection. |
| `AllUserGroupId` | `string` | Optional | The unique identifier of ALL group. |
| `AcceptLanguage` | `string` | Optional | The supported accept language by the cluster. |
| `AllUserGroupMemberUserCount` | `int?` | Optional | The count of users of ALL group. |
| `LogicalModelVersion` | `int?` | Optional | The version number of logical model of the cluster. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "release_version": "release_version2",
  "time_zone": "time_zone4",
  "locale": "locale0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

