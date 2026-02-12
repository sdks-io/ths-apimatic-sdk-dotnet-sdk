
# Metadata Association Item

*This model accepts additional fields of type object.*

## Structure

`MetadataAssociationItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionConfig` | [`ActionConfig`](../../doc/models/action-config.md) | Required | Specify that the association is enabled for the metadata object |
| `Identifier` | `string` | Required | Unique ID or name of the metadata. |
| `Type` | `string` | Required | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "action_config": {
    "position": "position8",
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "identifier": "identifier2",
  "type": "type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

