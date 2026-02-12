
# Principals List Item

*This model accepts additional fields of type object.*

## Structure

`PrincipalsListItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Required | Unique ID or name of the user or group. |
| `Type` | `string` | Required | Principal type. Valid values are |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "type2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

