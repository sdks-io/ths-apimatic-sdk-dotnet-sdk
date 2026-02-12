
# Collection Delete Response

Response object for delete collection operation.

*This model accepts additional fields of type object.*

## Structure

`CollectionDeleteResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MetadataDeleted` | [`List<CollectionDeleteTypeIdentifiers>`](../../doc/models/collection-delete-type-identifiers.md) | Optional | List of metadata objects that were successfully deleted. |
| `MetadataSkipped` | [`List<CollectionDeleteTypeIdentifiers>`](../../doc/models/collection-delete-type-identifiers.md) | Optional | List of metadata objects that were skipped during deletion.<br>Objects may be skipped due to lack of permissions, dependencies, or other constraints. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_deleted": [
    {
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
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
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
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
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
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
  "metadata_skipped": [
    {
      "type": "type2",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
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
      "type": "type2",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

