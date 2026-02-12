
# Cluster Non Embed Access

Cluster-level non-embed access configuration.

*This model accepts additional fields of type object.*

## Structure

`ClusterNonEmbedAccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BlockFullAppAccess` | `bool?` | Optional | Block full application access for non-embedded usage. |
| `GroupsWithAccess` | [`List<GroupInfo>`](../../doc/models/group-info.md) | Optional | Groups that have non-embed full app access.<br>Only applicable when orgs feature is disabled. Use org_preferences when org feature is enabled. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "block_full_app_access": false,
  "groups_with_access": [
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

