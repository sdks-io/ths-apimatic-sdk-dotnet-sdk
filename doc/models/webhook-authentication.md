
# Webhook Authentication

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApiKey` | [`WebhookAuthApiKey`](../../doc/models/webhook-auth-api-key.md) | Optional | - |
| `BasicAuth` | [`WebhookAuthBasicAuth`](../../doc/models/webhook-auth-basic-auth.md) | Optional | - |
| `BearerToken` | `string` | Optional | Redacted Bearer token authentication configuration. |
| `Oauth2` | [`WebhookAuthOauth2`](../../doc/models/webhook-auth-oauth-2.md) | Optional | - |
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
  "BEARER_TOKEN": "BEARER_TOKEN0",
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

