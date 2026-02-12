
# User

*This model accepts additional fields of type object.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier of the user. |
| `Name` | `string` | Required | Name of the user. |
| `DisplayName` | `string` | Required | Display name of the user. |
| `Visibility` | [`Visibility`](../../doc/models/visibility.md) | Required | Visibility of the users. The `SHARABLE` property makes a user visible to other users and group, who can share objects with the user. |
| `AuthorId` | `string` | Optional | Unique identifier of author of the user. |
| `CanChangePassword` | `bool?` | Optional | Defines whether the user can change their password. |
| `CompleteDetail` | `bool?` | Optional | Defines whether the response has complete detail of the user. |
| `CreationTimeInMillis` | `double?` | Optional | Creation time of the user in milliseconds. |
| `CurrentOrg` | [`Org`](../../doc/models/org.md) | Optional | The current Org context of the user. |
| `Deleted` | `bool?` | Optional | Indicates whether the user is deleted. |
| `Deprecated` | `bool?` | Optional | Indicates whether the user is deprecated. |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | Type of the user account. |
| `AccountStatus` | [`AccountStatus?`](../../doc/models/account-status.md) | Optional | Status of the user account. |
| `Email` | `string` | Optional | Email of the user. |
| `ExpirationTimeInMillis` | `double?` | Optional | Expiration time of the user in milliseconds. |
| `External` | `bool?` | Optional | Indicates whether the user is external. |
| `FavoriteMetadata` | [`List<FavoriteMetadataItem>`](../../doc/models/favorite-metadata-item.md) | Optional | Metadata objects to add to the users' favorites list. |
| `FirstLoginTimeInMillis` | `double?` | Optional | Timestamp of the first login session of the user in milliseconds. |
| `GroupMask` | `int?` | Optional | Group mask of the user. |
| `Hidden` | `bool?` | Optional | Indicates whether the user is hidden. |
| `HomeLiveboard` | [`ObjectIdAndName`](../../doc/models/object-id-and-name.md) | Optional | The object representation with ID and Name. |
| `IncompleteDetails` | `object` | Optional | Incomplete details of user if any present. |
| `IsFirstLogin` | `bool?` | Optional | Indicates whether it is first login of the user. |
| `ModificationTimeInMillis` | `double?` | Optional | Last modified time of the user in milliseconds. |
| `ModifierId` | `string` | Optional | Unique identifier of modifier of the user. |
| `NotifyOnShare` | `bool?` | Optional | User preference for receiving email notifications on shared Answers or Liveboard. |
| `OnboardingExperienceCompleted` | `bool?` | Optional | The user preference for turning off the onboarding experience. |
| `Orgs` | [`List<Org>`](../../doc/models/org.md) | Optional | Orgs to which the user belongs. |
| `OwnerId` | `string` | Optional | Unique identifier of owner of the user. |
| `ParentType` | [`ParentType?`](../../doc/models/parent-type.md) | Optional | Parent type of the user. |
| `Privileges` | `List<string>` | Optional | Privileges which are assigned to the user. |
| `ShowOnboardingExperience` | `bool?` | Optional | User's preference to revisit the new user onboarding experience. |
| `SuperUser` | `bool?` | Optional | Indicates whether the user is a super user. |
| `SystemUser` | `bool?` | Optional | Indicates whether the user is a system user. |
| `Tags` | [`List<ObjectIdAndName>`](../../doc/models/object-id-and-name.md) | Optional | Tags associated with the user. |
| `TenantId` | `string` | Optional | Unique identifier of tenant of the user. |
| `UserGroups` | [`List<ObjectIdAndName>`](../../doc/models/object-id-and-name.md) | Optional | Groups to which the user is assigned. |
| `UserInheritedGroups` | [`List<ObjectIdAndName>`](../../doc/models/object-id-and-name.md) | Optional | Inherited User Groups which the user is part of. |
| `WelcomeEmailSent` | `bool?` | Optional | Indicates whether welcome email is sent for the user. |
| `OrgPrivileges` | `object` | Optional | Privileges which are assigned to the user with org. |
| `PreferredLocale` | `string` | Optional | Locale for the user. |
| `UseBrowserLanguage` | `bool?` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `ExtendedProperties` | `object` | Optional | Properties for the user |
| `ExtendedPreferences` | `object` | Optional | Preferences for the user |
| `UserParameters` | `object` | Optional | User Parameters which are specified for the user via JWToken |
| `AccessControlProperties` | `object` | Optional | Access Control Properties which are specified for the user via JWToken |
| `VariableValues` | `object` | Optional | Formula Variables which are specified for the user via JWToken |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "display_name": "display_name6",
  "visibility": "SHARABLE",
  "author_id": "author_id6",
  "can_change_password": false,
  "complete_detail": false,
  "creation_time_in_millis": 74.38,
  "current_org": {
    "id": 80,
    "name": "name2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

