
# Update Collection Request

*This model accepts additional fields of type object.*

## Structure

`UpdateCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the collection. |
| `Description` | `string` | Optional | Description of the collection. |
| `Metadata` | [`List<CollectionMetadataInput>`](../../doc/models/collection-metadata-input.md) | Optional | Metadata objects to add, remove, or replace in the collection. |
| `Operation` | [`Operation3?`](../../doc/models/operation-3.md) | Optional | Type of update operation. Default operation type is REPLACE.<br><br>**Default**: `Operation3.REPLACE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name2",
  "description": "description2",
  "metadata": [
    {
      "type": "LIVEBOARD",
      "identifiers": [
        "identifiers2",
        "identifiers3",
        "identifiers4"
      ],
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

