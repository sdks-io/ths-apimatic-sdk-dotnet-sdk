
# Create Collection Request

*This model accepts additional fields of type object.*

## Structure

`CreateCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the collection. |
| `Description` | `string` | Optional | Description of the collection. |
| `Metadata` | [`List<CollectionMetadataInput>`](../../doc/models/collection-metadata-input.md) | Optional | Metadata objects to add to the collection. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "description": "description6",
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
    },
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
    },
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

