
# Search Security Settings Request

*This model accepts additional fields of type object.*

## Structure

`SearchSecuritySettingsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Scope` | [`Scope1?`](../../doc/models/scope-1.md) | Optional | Scope of security settings to retrieve. CLUSTER returns cluster-level settings,<br>ORG returns org-level settings for the current org.<br>If not specified, returns both cluster and org settings based on user privileges. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "scope": "CLUSTER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

