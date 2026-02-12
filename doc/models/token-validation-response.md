
# Token Validation Response

*This model accepts additional fields of type object.*

## Structure

`TokenValidationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreationTimeInMillis` | `double` | Required | Token creation time in milliseconds. |
| `ExpirationTimeInMillis` | `double` | Required | Token expiration time in milliseconds. |
| `Scope` | [`Scope`](../../doc/models/scope.md) | Required | - |
| `ValidForUserId` | `string` | Required | Username to whom the token is issued. |
| `TokenType` | `string` | Required | Type of token. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "creation_time_in_millis": 2.98,
  "expiration_time_in_millis": 192.0,
  "scope": {
    "access_type": "access_type8",
    "org_id": 214,
    "metadata_id": "metadata_id2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "valid_for_user_id": "valid_for_user_id4",
  "token_type": "token_type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

