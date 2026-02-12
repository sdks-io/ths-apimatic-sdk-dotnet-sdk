
# Collection Metadata Input

Input type for metadata to be added to a collection.

*This model accepts additional fields of type object.*

## Structure

`CollectionMetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type27`](../../doc/models/type-27.md) | Required | Type of metadata object. |
| `Identifiers` | `List<string>` | Required | List of unique IDs or names of metadata objects. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LOGICAL_TABLE",
  "identifiers": [
    "identifiers2"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

