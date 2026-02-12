
# Sorting Options

Sort options.

*This model accepts additional fields of type object.*

## Structure

`SortingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldName` | `string` | Optional | Name of the field to apply the sort on. |
| `Order` | `string` | Optional | Sort order : ASC(Ascending) or DESC(Descending). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "field_name8",
  "order": "order8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

