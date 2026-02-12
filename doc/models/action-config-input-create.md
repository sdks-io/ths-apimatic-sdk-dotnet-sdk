
# Action Config Input Create

Specify that the association is enabled for the metadata object Default

*This model accepts additional fields of type object.*

## Structure

`ActionConfigInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Position` | [`Position?`](../../doc/models/position.md) | Optional | Position of the Custom action on the Metadata object. Earlier naming convention: context.<br><br>**Default**: `Position.MENU` |
| `Visibility` | `bool?` | Optional | Visibility of the metadata association with custom action. Earlier naming convention: enabled<br><br>**Default**: `true` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "position": "MENU",
  "visibility": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

