
# Get Token Response

*This model accepts additional fields of type object.*

## Structure

`GetTokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Token` | `string` | Required | Bearer auth token. |
| `CreationTimeInMillis` | `double` | Required | Token creation time in milliseconds. |
| `ExpirationTimeInMillis` | `double` | Required | Token expiration time in milliseconds. |
| `ValidForUserId` | `string` | Required | Username to whom the token is issued. |
| `ValidForUsername` | `string` | Required | Unique identifier of the user to whom the token is issued. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "token8",
  "creation_time_in_millis": 144.36,
  "expiration_time_in_millis": 44.66,
  "valid_for_user_id": "valid_for_user_id0",
  "valid_for_username": "valid_for_username8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

