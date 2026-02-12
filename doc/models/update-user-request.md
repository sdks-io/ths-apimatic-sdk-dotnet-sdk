
# Update User Request

*This model accepts additional fields of type object.*

## Structure

`UpdateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the user. The username string must be unique. |
| `DisplayName` | `string` | Optional | A unique display name string for the user account, usually their first and last name |
| `Visibility` | [`Visibility9?`](../../doc/models/visibility-9.md) | Optional | Visibility of the users. When set to SHARABLE, the user is visible to other users and groups when they try to share an object. |
| `Email` | `string` | Optional | Email of the user account |
| `AccountStatus` | [`AccountStatus2?`](../../doc/models/account-status-2.md) | Optional | Current status of the user account. The `SUSPENDED` user state indicates a transitional state applicable to IAMv2 users only. |
| `NotifyOnShare` | `bool?` | Optional | User preference for receiving email notifications when another ThoughtSpot user<br>shares a metadata object such as Answer, Liveboard, or Worksheet. |
| `ShowOnboardingExperience` | `bool?` | Optional | The user preference for revisiting the onboarding experience. |
| `OnboardingExperienceCompleted` | `bool?` | Optional | Indicates if the user has completed the onboarding and allows turning off the onboarding walkthrough. |
| `AccountType` | [`AccountType2?`](../../doc/models/account-type-2.md) | Optional | Type of the account. |
| `GroupIdentifiers` | `List<string>` | Optional | GUIDs or names of the groups. |
| `HomeLiveboardIdentifier` | `string` | Optional | GUID of the Liveboard to set a default Liveboard for the user. ThoughtSpot displays<br>this Liveboard on the Home page when the user logs in. |
| `FavoriteMetadata` | [`List<FavoriteMetadataInput>`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects to add to the user's favorites list. |
| `OrgIdentifiers` | `List<string>` | Optional | IDs of the Orgs. |
| `Operation` | [`Operation5?`](../../doc/models/operation-5.md) | Optional | Type of update operation. Default operation type is REPLACE<br><br>**Default**: `Operation5.REPLACE` |
| `PreferredLocale` | [`PreferredLocale1?`](../../doc/models/preferred-locale-1.md) | Optional | Locale for the user. When setting this value, do not set use_browser_language<br>to true, otherwise the browser's language setting will take precedence and the<br>preferred_locale value will be ignored. |
| `UseBrowserLanguage` | `bool?` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `ExtendedProperties` | `object` | Optional | Properties for the user |
| `ExtendedPreferences` | `object` | Optional | Preferences for the user |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name4",
  "display_name": "display_name4",
  "visibility": "SHARABLE",
  "email": "email2",
  "account_status": "EXPIRED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

