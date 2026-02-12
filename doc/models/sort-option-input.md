
# Sort Option Input

*This model accepts additional fields of type object.*

## Structure

`SortOptionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | [`FieldName2?`](../../doc/models/field-name-2.md) | Optional | Name of the field to apply the sort on. |
| `Order` | [`Order?`](../../doc/models/order.md) | Optional | Sort order : ASC(Ascending) or DESC(Descending). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "AUTHOR",
  "order": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

