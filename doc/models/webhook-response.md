
# Webhook Response

*This model accepts additional fields of type object.*

## Structure

`WebhookResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier of the webhook configuration. |
| `Name` | `string` | Required | Name of the webhook configuration. |
| `Description` | `string` | Optional | Description of the webhook configuration. |
| `Org` | [`WebhookOrg`](../../doc/models/webhook-org.md) | Optional | - |
| `Url` | `string` | Required | The webhook endpoint URL. |
| `UrlParams` | `object` | Optional | Additional URL parameters as key-value pairs. |
| `Events` | [`List<Event>`](../../doc/models/event.md) | Required | List of events this webhook subscribes to. |
| `Authentication` | [`WebhookAuthentication`](../../doc/models/webhook-authentication.md) | Optional | - |
| `SignatureVerification` | [`WebhookSignatureVerification`](../../doc/models/webhook-signature-verification.md) | Optional | - |
| `AdditionalHeaders` | [`List<WebhookKeyValuePair>`](../../doc/models/webhook-key-value-pair.md) | Optional | Additional headers as an array of key-value pairs. <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `CreationTimeInMillis` | `double` | Required | Creation time of the webhook configuration in milliseconds. |
| `ModificationTimeInMillis` | `double` | Required | Last modified time of the webhook configuration in milliseconds. |
| `CreatedBy` | [`WebhookUser`](../../doc/models/webhook-user.md) | Optional | - |
| `LastModifiedBy` | [`WebhookUser`](../../doc/models/webhook-user.md) | Optional | - |
| `StorageDestination` | [`StorageDestination`](../../doc/models/storage-destination.md) | Optional | Storage destination configuration for webhook payload delivery. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "description": "description2",
  "org": {
    "id": "id6",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "url": "url6",
  "url_params": {
    "key1": "val1",
    "key2": "val2"
  },
  "events": [
    "LIVEBOARD_SCHEDULE"
  ],
  "authentication": {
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
  },
  "signature_verification": {
    "type": "type6",
    "header": "header2",
    "algorithm": "algorithm8",
    "secret": "secret0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creation_time_in_millis": 243.82,
  "modification_time_in_millis": 237.58,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

