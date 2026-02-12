
# Publish Metadata List Item

*This model accepts additional fields of type object.*

## Structure

`PublishMetadataListItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Identifier` | `string` | Required | Unique ID or name of the metadata. |
| `Type` | [`Type19?`](../../doc/models/type-19.md) | Optional | Type of metadata. Required if identifier is name. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "ANSWER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

