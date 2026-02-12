
# Webhook Authentication Input

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthenticationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApiKey` | [`WebhookAuthApiKeyInput`](../../doc/models/webhook-auth-api-key-input.md) | Optional | - |
| `BasicAuth` | [`WebhookAuthBasicAuthInput`](../../doc/models/webhook-auth-basic-auth-input.md) | Optional | - |
| `BearerToken` | `string` | Optional | Bearer token authentication configuration. |
| `Oauth2` | [`WebhookAuthOauth2Input`](../../doc/models/webhook-auth-oauth-2-input.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "API_KEY": {
    "key": "key6",
    "value": "value8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "BASIC_AUTH": {
    "username": "username2",
    "password": "password2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "BEARER_TOKEN": "BEARER_TOKEN2",
  "OAUTH2": {
    "authorization_url": "authorization_url8",
    "client_id": "client_id0",
    "client_secret": "client_secret6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

