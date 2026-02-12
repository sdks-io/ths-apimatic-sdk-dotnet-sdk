
# System Config

*This model accepts additional fields of type object.*

## Structure

`SystemConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OnboardingContentUrl` | `string` | Optional | - |
| `SamlEnabled` | `bool?` | Optional | - |
| `OktaEnabled` | `bool?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "onboarding_content_url": "onboarding_content_url0",
  "saml_enabled": false,
  "okta_enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

