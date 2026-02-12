
# Collection Entity Identifier

Entity identifier with name.

*This model accepts additional fields of type object.*

## Structure

`CollectionEntityIdentifier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Unique identifier of the entity. |
| `Name` | `string` | Optional | Name of the entity. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier6",
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

