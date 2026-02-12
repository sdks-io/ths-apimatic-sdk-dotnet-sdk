
# Default Action Config Input Create

Default Custom action configuration. This includes the custom action's visibility across all visualizations and Answers. By default, a custom action is added to all visualizations and Answers.

*This model accepts additional fields of type object.*

## Structure

`DefaultActionConfigInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Visibility` | `bool?` | Optional | Custom action is available on all visualizations. Earlier naming convention: LOCAL/GLOBAL. TRUE signifies GLOBAL for backward compatibility.<br>Default: true<br><br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "visibility": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

