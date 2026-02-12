
# Runtime Filters

Objects to apply the Runtime_Filters.

*This model accepts additional fields of type object.*

## Structure

`RuntimeFilters`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ColumnName` | `string` | Required | The column name to apply filter. |
| `Values` | `List<string>` | Required | Value of the filters. |
| `Operator` | [`Operator`](../../doc/models/operator.md) | Required | Operator value. Example: EQ |
| `Persist` | `bool?` | Optional | Flag to persist the runtime filters. <br/>  <span class="since-beta-tag">Version: 9.12.0.cl or later</span><br><br>**Default**: `false` |
| `Objects` | [`List<UserObject>`](../../doc/models/user-object.md) | Optional | Object to apply the runtime filter. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "column_name": "column_name4",
  "values": [
    "values0",
    "values1"
  ],
  "operator": "EQ",
  "persist": false,
  "objects": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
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

