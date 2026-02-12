
# Response Incomplete Entity

Unique ID of the incomplete worksheet.

*This model accepts additional fields of type object.*

## Structure

`ResponseIncompleteEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | - |
| `Name` | `string` | Required | Name of the incomplete worksheet. |
| `Error` | `string` | Required | Error details related to the incomplete conversion. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "error": "error6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

