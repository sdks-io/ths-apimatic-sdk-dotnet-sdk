
# Create User Request

*This model accepts additional fields of type object.*

## Structure

`CreateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the user. The username string must be unique. |
| `DisplayName` | `string` | Required | A unique display name string for the user account, usually their first and last name |
| `Password` | `string` | Optional | Password for the user account. For IAMv2 users, you must set this password if you do not want to trigger an activation email. |
| `Email` | `string` | Required | Email of the user account |
| `AccountType` | [`AccountType2?`](../../doc/models/account-type-2.md) | Optional | Type of the account.<br><br>**Default**: `AccountType2.LOCAL_USER` |
| `AccountStatus` | [`AccountStatus2?`](../../doc/models/account-status-2.md) | Optional | Current status of the user account. The `SUSPENDED` user state indicates a transitional state applicable to IAMv2 users only.<br><br>**Default**: `AccountStatus2.ACTIVE` |
| `OrgIdentifiers` | `List<string>` | Optional | List of Org IDs to which the user belongs. |
| `GroupIdentifiers` | `List<string>` | Optional | GUIDs or names of the groups to which the newly created user belongs. |
| `Visibility` | [`Visibility9?`](../../doc/models/visibility-9.md) | Optional | Visibility of the users. When set to SHARABLE, the user is visible to other users and groups when they try to share an object.<br><br>**Default**: `Visibility9.SHARABLE` |
| `NotifyOnShare` | `bool?` | Optional | User preference for receiving email notifications when another ThoughtSpot<br>user shares a metadata object such as Answer, Liveboard, or Worksheet.<br><br>**Default**: `true` |
| `ShowOnboardingExperience` | `bool?` | Optional | The user preference for revisiting the onboarding experience.<br><br>**Default**: `true` |
| `OnboardingExperienceCompleted` | `bool?` | Optional | flag to get the on-boarding experience is completed or not.<br><br>**Default**: `false` |
| `HomeLiveboardIdentifier` | `string` | Optional | GUID of the Liveboard to set a default Liveboard for the user.<br>ThoughtSpot displays this Liveboard on the Home page when the user logs in. |
| `FavoriteMetadata` | [`List<FavoriteMetadataInput>`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects to add to the user's favorites list. |
| `PreferredLocale` | [`PreferredLocale1?`](../../doc/models/preferred-locale-1.md) | Optional | Locale for the user. When setting this value, do not set use_browser_language<br>to true, otherwise the browser's language setting will take precedence and the<br>preferred_locale value will be ignored. |
| `UseBrowserLanguage` | `bool?` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `ExtendedProperties` | `object` | Optional | Properties for the user |
| `ExtendedPreferences` | `object` | Optional | Preferences for the user |
| `TriggerWelcomeEmail` | `bool?` | Optional | Flag to indicate whether welcome email should be sent to user. This parameter is applied only on clusters on which IAM is disabled. |
| `TriggerActivationEmail` | `bool?` | Optional | Flag to indicate whether activation email should be sent to the user. Default value for IAMv2 users is set to true. Users must either set this to false, or enter a valid<br>password if they do not want to trigger an activation email. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "display_name": "display_name8",
  "email": "email8",
  "account_type": "LOCAL_USER",
  "account_status": "ACTIVE",
  "visibility": "SHARABLE",
  "notify_on_share": true,
  "show_onboarding_experience": true,
  "onboarding_experience_completed": false,
  "password": "password2",
  "org_identifiers": [
    "org_identifiers3",
    "org_identifiers4",
    "org_identifiers5"
  ],
  "group_identifiers": [
    "group_identifiers8",
    "group_identifiers9",
    "group_identifiers0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

