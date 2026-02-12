
# Share Metadata Type Input

*This model accepts additional fields of type object.*

## Structure

`ShareMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`Type21?`](../../doc/models/type-21.md) | Optional | Type of metadata.<br><br>Type of metadata. Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `Identifier` | `string` | Required | Unique ID or name of the metadata object. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ANSWER",
  "identifier": "identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

