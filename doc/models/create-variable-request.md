
# Create Variable Request

*This model accepts additional fields of type object.*

## Structure

`CreateVariableRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type9`](../../doc/models/type-9.md) | Required | Type of variable |
| `Name` | `string` | Required | Name of the variable. This is unique across the cluster. |
| `IsSensitive` | `bool?` | Optional | If the variable contains sensitive values like passwords<br><br>**Default**: `false` |
| `DataType` | [`DataType?`](../../doc/models/data-type.md) | Optional | Variable Data Type, only for formula_variable type, leave empty for others <br/>  <span class="since-beta-tag">Version: 10.15.0.cl or later</span> |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "FORMULA_VARIABLE",
  "name": "name2",
  "is_sensitive": false,
  "data_type": "INT64",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

