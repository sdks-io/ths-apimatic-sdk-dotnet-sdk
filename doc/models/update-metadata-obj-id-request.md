
# Update Metadata Obj Id Request

*This model accepts additional fields of type object.*

## Structure

`UpdateMetadataObjIdRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`List<UpdateObjIdInput>`](../../doc/models/update-obj-id-input.md) | Required | List of metadata objects to update their object IDs. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "metadata_identifier": "metadata_identifier2",
      "type": "ACTION_OBJECT",
      "current_obj_id": "current_obj_id4",
      "new_obj_id": "new_obj_id4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

