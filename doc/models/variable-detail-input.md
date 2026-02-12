
# Variable Detail Input

Input for variable details in search

*This model accepts additional fields of type object.*

## Structure

`VariableDetailInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Unique ID or name of the variable |
| `Type` | [`Type9?`](../../doc/models/type-9.md) | Optional | Type of variable |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the variable. User % for a wildcard match |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier6",
  "type": "FORMULA_VARIABLE",
  "name_pattern": "name_pattern2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

