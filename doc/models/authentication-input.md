
# Authentication Input

Authorization type for the custom action.

*This model accepts additional fields of type object.*

## Structure

`AuthenticationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApiKey` | [`ApiKeyInput`](../../doc/models/api-key-input.md) | Optional | With API key auth, you send a key-value pair to the API either in the request headers or query parameters. |
| `BasicAuth` | [`BasicAuthInput`](../../doc/models/basic-auth-input.md) | Optional | Basic Auth: Basic authentication involves sending a verified username and password with your request. |
| `BearerToken` | `string` | Optional | Bearer tokens enable requests to authenticate using an access key. |
| `NOauth` | `string` | Optional | No authorization. If your request doesn't require authorization. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "API_Key": {
    "key": "key8",
    "value": "value0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Basic_Auth": {
    "password": "password2",
    "username": "username2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Bearer_Token": "Bearer_Token4",
  "No_Auth": "No_Auth8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

