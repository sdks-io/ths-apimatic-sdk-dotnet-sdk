
# Webhook Signature Verification Input

*This model accepts additional fields of type object.*

## Structure

`WebhookSignatureVerificationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required, Constant | Signature verification method type.<br><br>**Value**: `"HMAC_SHA256"` |
| `Header` | `string` | Required | HTTP header where the signature is sent. |
| `Algorithm` | `string` | Required, Constant | Hash algorithm used for signature verification.<br><br>**Value**: `"SHA256"` |
| `Secret` | `string` | Required | Shared secret used for HMAC signature generation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "HMAC_SHA256",
  "header": "header8",
  "algorithm": "SHA256",
  "secret": "secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

