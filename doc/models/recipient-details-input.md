
# Recipient Details Input

Recipients of the scheduled job notification.

*This model accepts additional fields of type object.*

## Structure

`RecipientDetailsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emails` | `List<string>` | Optional | Emails of the recipients. |
| `Principals` | [`List<PrincipalsListItemInput>`](../../doc/models/principals-list-item-input.md) | Optional | User or groups to be set as recipients of the schedule notifications. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "emails": [
    "emails9",
    "emails0",
    "emails1"
  ],
  "principals": [
    {
      "identifier": "identifier6",
      "type": "type4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

