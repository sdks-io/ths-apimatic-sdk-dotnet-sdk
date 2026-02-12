
# Search Communication Channel Preferences Request

*This model accepts additional fields of type object.*

## Structure

`SearchCommunicationChannelPreferencesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClusterPreferences` | [`List<ClusterPreference>`](../../doc/models/cluster-preference.md) | Optional | Event types to search for in cluster-level preferences. |
| `OrgPreferences` | [`List<OrgPreferenceSearchCriteriaInput>`](../../doc/models/org-preference-search-criteria-input.md) | Optional | Org-specific search criteria. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_preferences": [
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE"
  ],
  "org_preferences": [
    {
      "org_identifier": "org_identifier0",
      "event_types": [
        "LIVEBOARD_SCHEDULE",
        "LIVEBOARD_SCHEDULE",
        "LIVEBOARD_SCHEDULE"
      ],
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

