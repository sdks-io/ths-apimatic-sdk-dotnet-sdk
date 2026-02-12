
# Filter Rules

Filter Rules to be applied on Objects.

*This model accepts additional fields of type object.*

## Structure

`FilterRules`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ColumnName` | `string` | Required | The name of the column to apply the filter on. |
| `Operator` | [`Operator1`](../../doc/models/operator-1.md) | Required | The operator to use for filtering. Example: EQ (equals), GT(greater than), etc. |
| `Values` | [`List<FilterRulesValues>`](../../doc/models/containers/filter-rules-values.md) | Required | This is List of a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "column_name": "column_name8",
  "operator": "GT",
  "values": [
    "String5",
    "String4",
    "String3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

