
# Principals Input

*This model accepts additional fields of type object.*

## Structure

`PrincipalsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Required | Unique ID or name of the principal object such as a user or group. |
| `Type` | [`Type4?`](../../doc/models/type-4.md) | Optional | Principal type. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier8",
  "type": "USER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

