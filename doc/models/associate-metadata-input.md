
# Associate Metadata Input

*This model accepts additional fields of type object.*

## Structure

`AssociateMetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionConfig` | [`ActionConfigInput`](../../doc/models/action-config-input.md) | Optional | Specify that the association is enabled for the metadata object Default |
| `Identifier` | `string` | Optional | Unique ID or name of the metadata. |
| `Type` | [`Type24?`](../../doc/models/type-24.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "action_config": {
    "position": "PRIMARY",
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "identifier": "identifier2",
  "type": "WORKSHEET",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

