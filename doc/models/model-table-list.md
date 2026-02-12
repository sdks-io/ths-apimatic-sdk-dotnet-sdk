
# Model Table List

*This model accepts additional fields of type object.*

## Structure

`ModelTableList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ModelName` | `string` | Required | Name of the Model. |
| `ModelPath` | `string` | Optional | Model directory path, this is optional param and required if there are duplicate models with the same name. |
| `Tables` | `List<string>` | Required | List of Tables. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "model_name": "model_name4",
  "model_path": "model_path8",
  "tables": [
    "tables0",
    "tables1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

