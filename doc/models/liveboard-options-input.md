
# Liveboard Options Input

Options to specify details of Liveboard.

*This model accepts additional fields of type object.*

## Structure

`LiveboardOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `VisualizationIdentifiers` | `List<string>` | Required | Unique ID or name of visualizations. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "visualization_identifiers": [
    "visualization_identifiers2",
    "visualization_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

