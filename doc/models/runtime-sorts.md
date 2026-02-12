
# Runtime Sorts

Objects to apply the Runtime_Sorts.

*This model accepts additional fields of type object.*

## Structure

`RuntimeSorts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ColumnName` | `string` | Optional | The column name to apply filter. |
| `Order` | [`Order5?`](../../doc/models/order-5.md) | Optional | Order for the sort. |
| `Persist` | `bool?` | Optional | Flag to persist the runtime sorts. <br/>  <span class="since-beta-tag">Version: 9.12.0.cl or later</span><br><br>**Default**: `false` |
| `Objects` | [`List<UserObject>`](../../doc/models/user-object.md) | Optional | Object to apply the runtime sort. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "persist": false,
  "column_name": "column_name8",
  "order": "ASC",
  "objects": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

