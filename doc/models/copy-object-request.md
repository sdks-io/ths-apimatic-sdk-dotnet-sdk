
# Copy Object Request

*This model accepts additional fields of type object.*

## Structure

`CopyObjectRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Optional | Description of the new object |
| `Identifier` | `string` | Required | GUID of metadata object to be copied (answer id or liveboard id) |
| `Type` | [`Type32?`](../../doc/models/type-32.md) | Optional | Type of metadata object |
| `Title` | `string` | Optional | Title of the new object |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description0",
  "identifier": "identifier2",
  "type": "LIVEBOARD",
  "title": "title4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

