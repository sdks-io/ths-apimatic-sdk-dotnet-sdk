
# Webhook Sort Options Input

*This model accepts additional fields of type object.*

## Structure

`WebhookSortOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | [`FieldName4?`](../../doc/models/field-name-4.md) | Optional | Name of the field to apply the sort on.<br><br>**Default**: `FieldName4.CREATED` |
| `Order` | [`Order4?`](../../doc/models/order-4.md) | Optional | Sort order: ASC (Ascending) or DESC (Descending).<br><br>**Default**: `Order4.DESC` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "CREATED",
  "order": "DESC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

