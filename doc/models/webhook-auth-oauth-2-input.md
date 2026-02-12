
# Webhook Auth Oauth 2 Input

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthOauth2Input`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationUrl` | `string` | Required | OAuth2 authorization server URL. |
| `ClientId` | `string` | Required | OAuth2 client identifier. |
| `ClientSecret` | `string` | Required | OAuth2 client secret key. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_url": "authorization_url0",
  "client_id": "client_id2",
  "client_secret": "client_secret8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

