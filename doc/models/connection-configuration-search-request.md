
# Connection Configuration Search Request

*This model accepts additional fields of type object.*

## Structure

`ConnectionConfigurationSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `ConfigurationIdentifier` | `string` | Optional | Unique ID or name of the configuration. |
| `PolicyType` | [`PolicyType1?`](../../doc/models/policy-type-1.md) | Optional | Type of policy. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier8",
  "configuration_identifier": "configuration_identifier0",
  "policy_type": "NO_POLICY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

