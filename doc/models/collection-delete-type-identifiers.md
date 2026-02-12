
# Collection Delete Type Identifiers

Group of metadata objects identified by type.

*This model accepts additional fields of type object.*

## Structure

`CollectionDeleteTypeIdentifiers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Type of the metadata object (e.g., Collection, Worksheet, Table). |
| `Identifiers` | [`List<GenericInfo>`](../../doc/models/generic-info.md) | Optional | List of metadata identifiers belonging to the given type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

