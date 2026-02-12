
# Connection Configuration Response

*This model accepts additional fields of type object.*

## Structure

`ConnectionConfigurationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConfigurationIdentifier` | `string` | Optional | - |
| `Name` | `string` | Optional | - |
| `Description` | `string` | Optional | - |
| `Configuration` | `object` | Optional | - |
| `PolicyPrincipals` | [`List<UserPrincipal>`](../../doc/models/user-principal.md) | Optional | - |
| `PolicyProcesses` | [`List<PolicyProcess>`](../../doc/models/policy-process.md) | Optional | - |
| `Disabled` | `bool?` | Optional | - |
| `DataWarehouseType` | [`DataWarehouseType1?`](../../doc/models/data-warehouse-type-1.md) | Optional | - |
| `PolicyType` | [`PolicyType?`](../../doc/models/policy-type.md) | Optional | - |
| `SameAsParent` | `bool?` | Optional | - |
| `PolicyProcessOptions` | [`PolicyProcessOptions`](../../doc/models/policy-process-options.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration_identifier": "configuration_identifier8",
  "name": "name0",
  "description": "description0",
  "configuration": {
    "key1": "val1",
    "key2": "val2"
  },
  "policy_principals": [
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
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

