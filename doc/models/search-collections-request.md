
# Search Collections Request

*This model accepts additional fields of type object.*

## Structure

`SearchCollectionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the Collection object.<br>Use '%' for wildcard match. |
| `RecordOffset` | `int?` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `RecordSize` | `int?` | Optional | The number of records that should be included.<br>-1 implies no pagination.<br><br>**Default**: `10` |
| `CollectionIdentifiers` | `List<string>` | Optional | Unique GUIDs of collections to search. Note: Collection names cannot be<br>used as identifiers since duplicate names are allowed. |
| `CreatedByUserIdentifiers` | `List<string>` | Optional | Filter collections by author. Provide unique IDs or names of users<br>who created the collections. |
| `IncludeMetadata` | `bool?` | Optional | Include collection metadata items in the response.<br><br>**Default**: `false` |
| `SortOptions` | [`SortOptions`](../../doc/models/sort-options.md) | Optional | Sort options. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "include_metadata": false,
  "name_pattern": "name_pattern8",
  "collection_identifiers": [
    "collection_identifiers9",
    "collection_identifiers0",
    "collection_identifiers1"
  ],
  "created_by_user_identifiers": [
    "created_by_user_identifiers9",
    "created_by_user_identifiers0",
    "created_by_user_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

