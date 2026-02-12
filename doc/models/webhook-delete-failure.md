
# Webhook Delete Failure

*This model accepts additional fields of type object.*

## Structure

`WebhookDeleteFailure`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier of the webhook that failed to delete. |
| `Name` | `string` | Required | Name of the webhook that failed to delete. |
| `Error` | `string` | Required | Error message describing why the deletion failed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "error": "error4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

