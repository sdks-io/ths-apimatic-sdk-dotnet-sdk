
# Update Role Request

*This model accepts additional fields of type object.*

## Structure

`UpdateRoleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the Role. |
| `Description` | `string` | Optional | Description of the Role. |
| `Privileges` | [`List<Privilege8>`](../../doc/models/privilege-8.md) | Optional | Privileges granted to the role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "description": "description4",
  "privileges": [
    "DEVELOPER",
    "DISABLE_PINBOARD_CREATION"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

