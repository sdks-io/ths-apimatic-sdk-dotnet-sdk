
# Update Connection Configuration Request

*This model accepts additional fields of type object.*

## Structure

`UpdateConnectionConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `Name` | `string` | Optional | Name of the configuration to update. |
| `Description` | `string` | Optional | Description of the configuration. |
| `SameAsParent` | `bool?` | Optional | Specifies whether the connection configuration should inherit all properties and authentication<br>type from its parent connection. This attribute is only applicable to parameterized connections.<br>When set to true, the configuration uses only the connection properties and authentication type<br>inherited from the parent. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span><br><br>**Default**: `false` |
| `PolicyProcessOptions` | [`PolicyProcessOptionsInput`](../../doc/models/policy-process-options-input.md) | Optional | This attribute is only applicable to parameterized connections. Ensure that the policy is<br>set to Processes to allow the configuration to be used exclusively for system processes. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `AuthenticationType` | [`AuthenticationType1?`](../../doc/models/authentication-type-1.md) | Optional | Type of authentication. |
| `Configuration` | `object` | Optional | Configuration properties in JSON. |
| `PolicyType` | [`PolicyType1?`](../../doc/models/policy-type-1.md) | Optional | Type of policy. |
| `PolicyPrincipals` | `List<string>` | Optional | Unique ID or name of the User and User Groups. |
| `PolicyProcesses` | [`List<PolicyProcess>`](../../doc/models/policy-process.md) | Optional | Action that the query performed on the data warehouse, such as SAGE_INDEXING and ROW_COUNT_STATS. |
| `Disable` | `bool?` | Optional | Indicates whether the configuration enable/disable.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier8",
  "same_as_parent": false,
  "disable": false,
  "name": "name2",
  "description": "description2",
  "policy_process_options": {
    "impersonate_user": "impersonate_user6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "authentication_type": "KEY_PAIR",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

