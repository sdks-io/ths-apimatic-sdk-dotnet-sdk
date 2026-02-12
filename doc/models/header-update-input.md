
# Header Update Input

Favorite object options.

*This model accepts additional fields of type object.*

## Structure

`HeaderUpdateInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Unique ID of a specified type to identify the header. |
| `ObjIdentifier` | `string` | Optional | Custom object identifier to uniquely identify header. |
| `Type` | [`Type15?`](../../doc/models/type-15.md) | Optional | Optional type of the header object. |
| `Attributes` | [`List<HeaderAttributeInput>`](../../doc/models/header-attribute-input.md) | Required | List of attributes to update |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "attributes": [
    {
      "name": "name4",
      "value": "value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "identifier": "identifier8",
  "obj_identifier": "obj_identifier8",
  "type": "LOGICAL_COLUMN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

