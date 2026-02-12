
# Object Id and Name

The object representation with ID and Name.

*This model accepts additional fields of type object.*

## Structure

`ObjectIdAndName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The unique identifier of the object. |
| `Name` | `string` | Optional | Name of the object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

