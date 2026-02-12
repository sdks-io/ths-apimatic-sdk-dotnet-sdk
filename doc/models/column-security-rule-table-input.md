
# Column Security Rule Table Input

*This model accepts additional fields of type object.*

## Structure

`ColumnSecurityRuleTableInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Optional | Name or GUID of the table |
| `ObjIdentifier` | `string` | Optional | Object ID of the table |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "obj_identifier": "obj_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

