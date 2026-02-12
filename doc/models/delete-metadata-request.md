
# Delete Metadata Request

*This model accepts additional fields of type object.*

## Structure

`DeleteMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`List<DeleteMetadataTypeInput>`](../../doc/models/delete-metadata-type-input.md) | Required | Metadata objects. |
| `DeleteDisabledObjects` | `bool?` | Optional | Indicates whether to delete disabled metadata objects.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "delete_disabled_objects": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

