
# Response Failed Entity

Unique ID of the failed worksheet.

*This model accepts additional fields of type object.*

## Structure

`ResponseFailedEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | - |
| `Name` | `string` | Required | Name of the worksheet that failed to convert. |
| `Error` | `string` | Required | Error details related to the failed conversion. |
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

