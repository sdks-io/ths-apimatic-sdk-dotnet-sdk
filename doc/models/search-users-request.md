
# Search Users Request

*This model accepts additional fields of type object.*

## Structure

`SearchUsersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Optional | GUID / name of the user to search |
| `DisplayName` | `string` | Optional | A unique display name string for the user account, usually their first and last name |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the User object. |
| `Visibility` | [`Visibility10?`](../../doc/models/visibility-10.md) | Optional | Visibility of the user |
| `Email` | `string` | Optional | Email of the user account |
| `GroupIdentifiers` | `List<string>` | Optional | GUID or name of the group to which the user belongs |
| `Privileges` | [`List<Privilege4>`](../../doc/models/privilege-4.md) | Optional | Privileges assigned to the user |
| `AccountType` | [`AccountType3?`](../../doc/models/account-type-3.md) | Optional | Type of the account |
| `AccountStatus` | [`AccountStatus3?`](../../doc/models/account-status-3.md) | Optional | Current status of the user account. |
| `NotifyOnShare` | `bool?` | Optional | User preference for receiving email notifications when another ThoughtSpot user<br>shares a metadata object such as Answer, Liveboard, or Worksheet. |
| `ShowOnboardingExperience` | `bool?` | Optional | The user preference for revisiting the onboarding experience |
| `OnboardingExperienceCompleted` | `bool?` | Optional | Indicates if the user has completed the onboarding walkthrough |
| `OrgIdentifiers` | `List<string>` | Optional | IDs or names of the Orgs to which the user belongs |
| `HomeLiveboardIdentifier` | `string` | Optional | Unique ID or name of the user's home Liveboard. |
| `FavoriteMetadata` | [`List<FavoriteMetadataInput>`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects which are assigned as favorites of the user. |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `SortOptions` | [`SortOptions`](../../doc/models/sort-options.md) | Optional | Sort options. |
| `RoleIdentifiers` | `List<string>` | Optional | Filters by the role assigned to the user. |
| `IncludeFavoriteMetadata` | `bool?` | Optional | Indicates if the user's favorite objects should be displayed.<br><br>**Default**: `false` |
| `IncludeVariableValues` | `bool?` | Optional | Indicates if the user's formula variable values should be included in the response.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "include_favorite_metadata": false,
  "include_variable_values": false,
  "user_identifier": "user_identifier8",
  "display_name": "display_name2",
  "name_pattern": "name_pattern6",
  "visibility": "SHARABLE",
  "email": "email4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

