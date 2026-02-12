
# Token

*This model accepts additional fields of type object.*

## Structure

`Token`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Token` | `string` | Required | Bearer auth token. |
| `CreationTimeInMillis` | `double` | Required | Token creation time in milliseconds. |
| `ExpirationTimeInMillis` | `double` | Required | Token expiration time in milliseconds. |
| `Scope` | [`Scope`](../../doc/models/scope.md) | Required | - |
| `ValidForUserId` | `string` | Required | Username to whom the token is issued. |
| `ValidForUsername` | `string` | Required | Unique identifier of the user to whom the token is issued. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "token0",
  "creation_time_in_millis": 67.78,
  "expiration_time_in_millis": 121.24,
  "scope": {
    "access_type": "access_type8",
    "org_id": 214,
    "metadata_id": "metadata_id2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "valid_for_user_id": "valid_for_user_id8",
  "valid_for_username": "valid_for_username6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

