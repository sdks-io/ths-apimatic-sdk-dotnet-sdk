
# Activate User Request

*This model accepts additional fields of type object.*

## Structure

`ActivateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserIdentifier` | `string` | Required | Unique ID or name of the user. |
| `AuthToken` | `string` | Required | Auth token for the user. |
| `Password` | `string` | Required | New password for the user to access the account. |
| `Properties` | `string` | Optional | Properties of the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifier": "user_identifier4",
  "auth_token": "auth_token4",
  "password": "password2",
  "properties": "properties0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

