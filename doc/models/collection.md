
# Collection

Response object for a collection.

*This model accepts additional fields of type object.*

## Structure

`Collection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier of the collection. |
| `Name` | `string` | Required | Name of the collection. |
| `Description` | `string` | Optional | Description of the collection. |
| `Metadata` | [`List<CollectionMetadataItem>`](../../doc/models/collection-metadata-item.md) | Optional | Metadata objects in the collection. |
| `CreatedAt` | `string` | Optional | Creation timestamp in milliseconds. |
| `UpdatedAt` | `string` | Optional | Last updated timestamp in milliseconds. |
| `AuthorName` | `string` | Optional | Name of the author who created the collection. |
| `AuthorId` | `string` | Optional | Unique identifier of the author. |
| `Org` | [`CollectionEntityIdentifier`](../../doc/models/collection-entity-identifier.md) | Optional | Entity identifier with name. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "description": "description0",
  "metadata": [
    {
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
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
    },
    {
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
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
    },
    {
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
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
  ],
  "created_at": "created_at8",
  "updated_at": "updated_at6",
  "author_name": "author_name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

