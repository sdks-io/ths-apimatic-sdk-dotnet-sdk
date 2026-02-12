
# Search Tags Request

*This model accepts additional fields of type object.*

## Structure

`SearchTagsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TagIdentifier` | `string` | Optional | Name or Id of the tag. |
| `NamePattern` | `string` | Optional | A pattern to match case-insensitive name of the Tag object. |
| `Color` | `string` | Optional | Color of the tag. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tag_identifier": "tag_identifier6",
  "name_pattern": "name_pattern0",
  "color": "color0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

