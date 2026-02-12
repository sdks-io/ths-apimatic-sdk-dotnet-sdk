
# Access Token

*This model accepts additional fields of type object.*

## Structure

`AccessToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | GUID of the auth token. |
| `Token` | `string` | Required | Bearer auth token. |
| `Org` | [`OrgInfo`](../../doc/models/org-info.md) | Required | - |
| `User` | [`UserInfo`](../../doc/models/user-info.md) | Required | - |
| `CreationTimeInMillis` | `double` | Required | Token creation time in milliseconds. |
| `ExpirationTimeInMillis` | `double` | Required | Token expiration time in milliseconds. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "token": "token6",
  "org": {
    "id": 36,
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "user": {
    "id": "id0",
    "name": "name0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creation_time_in_millis": 170.74,
  "expiration_time_in_millis": 18.28,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

