
# Lb Context Input

*This model accepts additional fields of type object.*

## Structure

`LbContextInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LiveboardIdentifier` | `string` | Required | Unique identifier of the liveboard. |
| `VisualizationIdentifier` | `string` | Required | Unique identifier of the visualization. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "liveboard_identifier": "liveboard_identifier8",
  "visualization_identifier": "visualization_identifier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

