
# Tag

*This model accepts additional fields of type object.*

## Structure

`Tag`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | - |
| `Id` | `string` | Required | - |
| `Color` | `string` | Optional | - |
| `Deleted` | `bool?` | Optional | - |
| `Hidden` | `bool?` | Optional | - |
| `External` | `bool?` | Optional | - |
| `Deprecated` | `bool?` | Optional | - |
| `CreationTimeInMillis` | `double?` | Optional | - |
| `ModificationTimeInMillis` | `double?` | Optional | - |
| `AuthorId` | `string` | Optional | - |
| `ModifierId` | `string` | Optional | - |
| `OwnerId` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "id": "id8",
  "color": "color8",
  "deleted": false,
  "hidden": false,
  "external": false,
  "deprecated": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

