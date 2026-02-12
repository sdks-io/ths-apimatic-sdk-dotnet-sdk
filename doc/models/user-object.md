
# User Object

Objects to apply the User_Object.

*This model accepts additional fields of type object.*

## Structure

`UserObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type11?`](../../doc/models/type-11.md) | Optional | Type of object.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier.<br><br>Specify the object type as `LOGICAL_TABLE`. |
| `Identifier` | `string` | Required | Unique name/id of the object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LOGICAL_TABLE",
  "identifier": "identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

