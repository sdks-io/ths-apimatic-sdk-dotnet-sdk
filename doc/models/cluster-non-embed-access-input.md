
# Cluster Non Embed Access Input

Input for cluster-level non-embed access configuration.

*This model accepts additional fields of type object.*

## Structure

`ClusterNonEmbedAccessInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BlockFullAppAccess` | `bool?` | Optional | Block full application access for non-embedded usage. |
| `GroupsIdentifiersWithAccess` | `List<string>` | Optional | Group identifiers that are allowed non-embed full app access.<br>Can only be set when orgs feature is disabled and block_full_app_access is true. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "block_full_app_access": false,
  "groups_identifiers_with_access": [
    "groups_identifiers_with_access3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

