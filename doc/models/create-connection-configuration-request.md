
# Create Connection Configuration Request

*This model accepts additional fields of type object.*

## Structure

`CreateConnectionConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Unique name for the configuration. |
| `Description` | `string` | Optional | Description of the configuration. |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `SameAsParent` | `bool?` | Optional | Specifies whether the connection configuration should inherit all properties and authentication<br>type from its parent connection. This attribute is only applicable to parameterized connections.<br>When set to true, the configuration uses only the connection properties and authentication type<br>inherited from the parent. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span><br><br>**Default**: `false` |
| `PolicyProcessOptions` | [`PolicyProcessOptionsInput`](../../doc/models/policy-process-options-input.md) | Optional | This attribute is only applicable to parameterized connections. Ensure that the policy is<br>set to Processes to allow the configuration to be used exclusively for system processes. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `AuthenticationType` | [`AuthenticationType?`](../../doc/models/authentication-type.md) | Optional | Type of authentication used for the connection.<br><br>**Default**: `AuthenticationType.SERVICE_ACCOUNT` |
| `Configuration` | `object` | Required | Configuration properties in JSON. |
| `PolicyType` | [`PolicyType1?`](../../doc/models/policy-type-1.md) | Optional | Type of policy.<br><br>**Default**: `PolicyType1.NO_POLICY` |
| `PolicyPrincipals` | `List<string>` | Optional | Unique ID or name of the User and User Groups. |
| `PolicyProcesses` | [`List<PolicyProcess>`](../../doc/models/policy-process.md) | Optional | Action that the query performed on the data warehouse, such as SAGE_INDEXING and ROW_COUNT_STATS. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "connection_identifier": "connection_identifier2",
  "same_as_parent": false,
  "authentication_type": "SERVICE_ACCOUNT",
  "configuration": {
    "key1": "val1",
    "key2": "val2"
  },
  "policy_type": "NO_POLICY",
  "description": "description6",
  "policy_process_options": {
    "impersonate_user": "impersonate_user6",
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

