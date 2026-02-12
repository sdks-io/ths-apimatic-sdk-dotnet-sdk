
# Org

The current Org context of the user.

*This model accepts additional fields of type object.*

## Structure

`Org`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int` | Required | The ID of the object. |
| `Name` | `string` | Required | Name of the object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": 100,
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

