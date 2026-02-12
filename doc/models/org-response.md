
# Org Response

*This model accepts additional fields of type object.*

## Structure

`OrgResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | Unique identifier of the Org. |
| `Name` | `string` | Optional | Name of the Org. |
| `Status` | [`Status?`](../../doc/models/status.md) | Optional | Status of the Org. |
| `Description` | `string` | Optional | Description of the Org. |
| `Visibility` | [`Visibility1?`](../../doc/models/visibility-1.md) | Optional | Visibility of the Org. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": 66,
  "name": "name8",
  "status": "ACTIVE",
  "description": "description8",
  "visibility": "SHOW",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

