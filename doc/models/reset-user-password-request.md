
# Reset User Password Request

*This model accepts additional fields of type object.*

## Structure

`ResetUserPasswordRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NewPassword` | `string` | Required | New password for the user. |
| `UserIdentifier` | `string` | Required | GUID or name of the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "new_password": "new_password2",
  "user_identifier": "user_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

