
# Webhook Auth Basic Auth

*This model accepts additional fields of type object.*

## Structure

`WebhookAuthBasicAuth`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Username` | `string` | Required | Username for basic authentication. |
| `Password` | `string` | Required | Password for basic authentication. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username8",
  "password": "password6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

