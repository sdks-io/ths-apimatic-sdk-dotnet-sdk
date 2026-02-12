
# Sort Option

*This model accepts additional fields of type object.*

## Structure

`SortOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | [`FieldName3?`](../../doc/models/field-name-3.md) | Optional | Name of the field to apply the sort on.<br><br>**Default**: `FieldName3.DEFAULT` |
| `Order` | [`Order?`](../../doc/models/order.md) | Optional | Sort order : ASC(Ascending) or DESC(Descending).<br><br>**Default**: `Order.ASC` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "DEFAULT",
  "order": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

