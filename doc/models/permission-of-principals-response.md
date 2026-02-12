
# Permission of Principals Response

*This model accepts additional fields of type object.*

## Structure

`PermissionOfPrincipalsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PrincipalPermissionDetails` | `object` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "principal_permission_details": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

