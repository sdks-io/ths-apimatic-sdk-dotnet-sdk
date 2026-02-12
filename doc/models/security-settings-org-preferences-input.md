
# Security Settings Org Preferences Input

Input for org-level security preferences configuration.
Note: cross-org operations are not supported currently.

*This model accepts additional fields of type object.*

## Structure

`SecuritySettingsOrgPreferencesInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrgIdentifier` | `string` | Required | Unique identifier or name of the org |
| `CorsWhitelistedUrls` | `List<string>` | Optional | Allowed origins for CORS for this org. |
| `NonEmbedAccess` | [`OrgNonEmbedAccessInput`](../../doc/models/org-non-embed-access-input.md) | Optional | Input for org-level non-embed access configuration. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "cors_whitelisted_urls": [
    "cors_whitelisted_urls5",
    "cors_whitelisted_urls6",
    "cors_whitelisted_urls7"
  ],
  "non_embed_access": {
    "block_full_app_access": false,
    "groups_identifiers_with_access": [
      "groups_identifiers_with_access7",
      "groups_identifiers_with_access8"
    ],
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

