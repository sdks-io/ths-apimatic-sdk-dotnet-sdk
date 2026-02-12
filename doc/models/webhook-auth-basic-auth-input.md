
# Webhook Auth Basic Auth Input

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthBasicAuthInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Username` | `string` | Required | Username for basic authentication. |
| `Password` | `string` | Required | Password for basic authentication. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username4",
  "password": "password0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

