
# Parameter Values

Filter Rules to be applied on Objects.

*This model accepts additional fields of type object.*

## Structure

`ParameterValues`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | The name of the column to apply the filter on. |
| `Values` | [`List<ParameterValuesValues>`](../../doc/models/containers/parameter-values-values.md) | Required | This is List of a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "values": [
    "String9",
    "String8",
    "String7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

