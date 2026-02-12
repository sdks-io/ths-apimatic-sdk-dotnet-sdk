
# Create Role Request

*This model accepts additional fields of type object.*

## Structure

`CreateRoleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Unique name of the Role. |
| `Description` | `string` | Optional | Description of the Role. |
| `Privileges` | [`List<Privilege2>`](../../doc/models/privilege-2.md) | Optional | Privileges granted to the Role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `ReadOnly` | `bool?` | Optional | <div><span class="since-beta-tag">Version: 10.5.0.cl or later</span></div><br>Indicates whether the role is read only. A readonly role can neither be updated nor deleted.<br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "read_only": false,
  "description": "description0",
  "privileges": [
    "CAN_ACCESS_ANALYST_STUDIO"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

