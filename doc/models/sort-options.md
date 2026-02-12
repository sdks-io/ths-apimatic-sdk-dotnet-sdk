
# Sort Options

Sort options.

*This model accepts additional fields of type object.*

## Structure

`SortOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | [`FieldName?`](../../doc/models/field-name.md) | Optional | Name of the field to apply the sort on. |
| `Order` | [`Order?`](../../doc/models/order.md) | Optional | Sort order : ASC(Ascending) or DESC(Descending). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "NAME",
  "order": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

