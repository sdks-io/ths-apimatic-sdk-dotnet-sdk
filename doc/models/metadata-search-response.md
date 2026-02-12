
# Metadata Search Response

Metadata Search Response Object.

*This model accepts additional fields of type object.*

## Structure

`MetadataSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataId` | `string` | Optional | Unique identifier of the metadata. |
| `MetadataName` | `string` | Optional | Name of the metadata. |
| `MetadataType` | [`MetadataType`](../../doc/models/metadata-type.md) | Required | Type of the metadata. |
| `MetadataObjId` | `string` | Optional | Custom identifier of the metadata.<br>(Available from 10.8.0.cl onwards) |
| `DependentObjects` | `object` | Optional | Details of dependent objects of the metadata objects. |
| `IncompleteObjects` | `object` | Optional | Details of incomplete information of the metadata objects if any. |
| `MetadataDetail` | `object` | Optional | Complete details of the metadata objects. |
| `MetadataHeader` | `object` | Optional | Header information of the metadata objects. |
| `VisualizationHeaders` | `object` | Optional | Visualization header information of the metadata objects. |
| `Stats` | `object` | Optional | Stats of the metadata object. Includes views, favorites, last_accessed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id6",
  "metadata_name": "metadata_name6",
  "metadata_type": "CONNECTION",
  "metadata_obj_id": "metadata_obj_id6",
  "dependent_objects": {
    "key1": "val1",
    "key2": "val2"
  },
  "incomplete_objects": [
    {
      "key1": "val1",
      "key2": "val2"
    },
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

