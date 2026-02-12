
# Delete Collection Request

*This model accepts additional fields of type object.*

## Structure

`DeleteCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CollectionIdentifiers` | `List<string>` | Required | Unique GUIDs of collections to delete. Note: Collection names cannot be<br>used as identifiers since duplicate names are allowed. |
| `DeleteChildren` | `bool?` | Optional | Flag to delete child objects of the collection that the user has access to.<br><br>**Default**: `false` |
| `DryRun` | `bool?` | Optional | Preview deletion without actually deleting. When set to true, returns<br>what would be deleted without performing the actual deletion.<br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "collection_identifiers": [
    "collection_identifiers9",
    "collection_identifiers0",
    "collection_identifiers1"
  ],
  "delete_children": false,
  "dry_run": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

