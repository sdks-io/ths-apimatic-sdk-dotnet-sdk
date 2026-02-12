
# Associate Metadata Input Create

*This model accepts additional fields of type object.*

## Structure

`AssociateMetadataInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionConfig` | [`ActionConfigInputCreate`](../../doc/models/action-config-input-create.md) | Optional | Specify that the association is enabled for the metadata object Default |
| `Identifier` | `string` | Required | Unique ID or name of the metadata. |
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
  "identifier": "identifier6",
  "type": "ANSWER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

