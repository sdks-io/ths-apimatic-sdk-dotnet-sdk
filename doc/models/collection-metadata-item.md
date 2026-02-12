
# Collection Metadata Item

Metadata item in a collection response.

*This model accepts additional fields of type object.*

## Structure

`CollectionMetadataItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Type of the metadata object. |
| `Identifiers` | [`List<CollectionEntityIdentifier>`](../../doc/models/collection-entity-identifier.md) | Optional | List of identifiers for this metadata type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type2",
  "identifiers": [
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
```

